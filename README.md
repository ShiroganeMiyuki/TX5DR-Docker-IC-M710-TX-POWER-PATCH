# Hamlib 4.7.1 / 5.0.0 · Icom IC-M710 功率修复版 libhamlib

> Patched `libhamlib.so` for **Icom IC-M710** (icmarine backend): fixes RF power control
> (`Failed to write capability: Command rejected by the rig` in TX5DR).

修复 **Icom IC-M710 通过 CAT 调功率被拒**（`Command rejected by the rig`）的 Hamlib 补丁版共享库，
按 Hamlib 版本提供两份：`libhamlib.so.4`（4.7.1）和 `libhamlib.so.5`（5.0.0）。

## 该用哪个文件

先看镜像里 `node.napi.node` 链接的是哪个 soname：

```bash
docker exec tx5dr-tx5dr-1 sh -c \
  'ldd /app/node_modules/hamlib/prebuilds/linux-x64/node.napi.node | grep hamlib'
```

| TX5DR 镜像 / node-hamlib | Hamlib | SONAME | 用哪个 |
|---|---|---|---|
| node-hamlib **0.7.9**（旧镜像） | 4.7.1 | `libhamlib.so.4` | `libhamlib.so.4` |
| node-hamlib **0.8.0+**（新镜像） | 5.0.0（commit `1dcc91f`） | `libhamlib.so.5` | `libhamlib.so.5` |

> 也可以看 `prebuilds/linux-x64/hamlib-source.txt`，里面写了打包用的 Hamlib 仓库和 commit。

## 现象

TX5DR 里调功率报：

```
[WSServer] writeRadioCapability failed RadioError: Command rejected by the rig
...
icmarine_transaction: cmd='TXP', param=0
write_block(): TX 23 bytes
read_string_generic(): RX 23 characters
Command rejected by the rig
```

IC-M710 的功率命令是 `$PICOA,90,01,TXP,<1-3>*hh<CR><LF>`，**只接受 1~3**，Hamlib 发出去的是 **0**。

## 根因

`rigs/icmarine/icm710.c` 的 set / get 换算不一致（0 基 vs 1 基）：

```c
/* icm710_set_level(): 0~1 → 0~2（0 基，错） */
case RIG_LEVEL_RFPOWER:
    value = (unsigned)(val.f * 2);

/* icm710_get_level(): 内部值 / 3，说明本该是 1/2/3 */
case RIG_LEVEL_RFPOWER:
    val->f = priv->rfpwr / 3.;
```

| UI 值 | 修前 `param` | 结果 | 修后 `param` |
|---|---|---|---|
| 0.33 | 0 | ❌ rejected | 1 |
| 0.40 | 0 | ❌ rejected | 1 |
| 0.59 | 1 | ✅ | 2 |
| 1.00 | 2 | ✅（**永远到不了 3 档满功率**） | 3 |

## 修改（4.7.1 和 5.0.0 代码完全相同，同一补丁）

`rigs/icmarine/icm710.c`：

```diff
     case RIG_LEVEL_RFPOWER:
-        value = (unsigned)(val.f * 2);
+        value = (unsigned)(val.f * 3.0 + 0.5);
+        if (value < 1) { value = 1; }
+        else if (value > 3) { value = 3; }
         SNPRINTF(lvlbuf, sizeof(lvlbuf), "%u", value);
         retval = icmarine_transaction(rig, CMD_RFPWR, lvlbuf, NULL);
```

## 文件

| 文件 | 说明 |
|---|---|
| `libhamlib.so.4` | Hamlib 4.7.1 补丁版（x86_64, Debian 13 trixie）· sha256 `<填>` |
| `libhamlib.so.5` | Hamlib 5.0.0 补丁版（commit `1dcc91f`, x86_64, trixie）· sha256 `<填>` |
| `patches/4.7.1.patch`、`patches/5.0.0.patch` | 对应版本的源码改动 |

依赖都只有 `libm` / `libc`（`ldd libhamlib.so.5` 可验）。

## 使用（TX5DR / Docker）

把对应版本的 `.so` 放进 compose 目录，然后在 `docker-compose.yaml` 里给 tx5dr 加一条 bind mount
并覆盖镜像里同路径的文件：

```yaml
services:
  tx5dr:
    volumes:
      # 4.7.1 镜像：
      - ./patched/libhamlib.so.4:/app/node_modules/hamlib/prebuilds/linux-x64/libhamlib.so.4:ro
      # 5.0.0 镜像（二选一，别两条都留）：
      # - ./patched/libhamlib.so.5:/app/node_modules/hamlib/prebuilds/linux-x64/libhamlib.so.5:ro
```

```bash
docker compose up -d
docker exec tx5dr-tx5dr-1 sh -c \
  'ldd /app/node_modules/hamlib/prebuilds/linux-x64/node.napi.node | grep hamlib'
```
确认 `ldd` 指向那份被挂载的文件，且文件大小已变。

> 升级镜像后 soname 可能变（4→5），要换对应文件 + 改挂载路径，旧的那条记得删。

## 验证

UI 里把功率依次设为 低 / 中 / 满：

```bash
docker logs -f --tail=0 tx5dr-tx5dr-1 2>&1 | grep -E "TXP|param=|rejected"
```

期望 `param=1` → `param=2` → `param=3`，且不再出现 `rejected`。

## 从源码编译

```bash
# 4.7.1：git clone --depth 1 -b 4.7.1 https://github.com/Hamlib/Hamlib.git
# 5.0.0：下载 commit 1dcc91f2ea73fc327139ecc38f926ece53adec1e
#       https://github.com/Hamlib/Hamlib/archive/1dcc91f...tar.gz

patch -p1 < ../patches/<版本>.patch
./autogen.sh
./configure --prefix=/usr --without-libusb --without-udev --without-cxx-binding
make -j$(nproc)
cp src/.libs/libhamlib.so.5.* ./libhamlib.so.5   # 4.7.1 则是 .so.4.*
```

## 兼容性 / 注意

- x86_64，glibc（Debian 13 trixie）编译。
- 只修了 `icm710.c`（IC-M710 实测）；`icmarine.c` 的 `icmarine_set_level` 有同样的 0 基偏移，
  影响 ICM-700PRO / 802 / 803，**本构建未包含**。
- 回滚：注释掉 volume，`docker compose up -d`。
- 日志里可能出现 `rig_get_cache_timeout_ms: called selection=0`——那是 5.0.0 的普通
  `RIG_DEBUG_TRACE` 打印（`rig_get_freq` 路径也有），**不是**错误原因。

## 更新记录

- **2026-12-17** · Hamlib 5.0.0 / node-hamlib 0.8.0：新增 `libhamlib.so.5`（soname 4→5，旧 `.so.4` 不再加载）。
- **2026-12-13** · Hamlib 4.7.1 / node-hamlib 0.7.9：初始 `libhamlib.so.4`。

## License

基于 [Hamlib](https://github.com/Hamlib/Hamlib)（LGPL-2.1-or-later），按 LGPL 同时提供源码链接与改动
（`patches/*.patch`）。与 Hamlib 上游、Icom、TX5DR 均无隶属关系。

## 相关

- Hamlib: https://github.com/Hamlib/Hamlib
- node-hamlib (npm `hamlib`, boybook): https://github.com/boybook/node-hamlib
