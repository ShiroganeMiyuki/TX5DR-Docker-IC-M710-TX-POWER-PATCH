# Hamlib 4.7.1 · Icom IC-M710 功率修复版 `libhamlib.so.4`

> Patched `libhamlib.so.4` (Hamlib 4.7.1) — fixes RF power control for the **Icom IC-M710**
> (icmarine backend). Resolves `Failed to write capability: Command rejected by the rig` in TX5DR.

基于 Hamlib 4.7.1 编译的 `libhamlib.so.4`，修复通过 CAT 调整 Icom IC-M710 发射功率时报
`Command rejected by the rig` 的问题。

## 现象

用 TX5DR（Docker 镜像 `boybook/tx-5dr`，内置 npm `hamlib` 0.7.9 的 prebuilt Hamlib 4.7.1）
连接 Icom IC-M710 时，在界面里拖动功率会报错：

```
[WSServer] writeRadioCapability failed RadioError: Command rejected by the rig
...
icmarine_transaction: cmd='TXP', param=0
write_block(): TX 23 bytes
read_string_generic(): RX 23 characters
Command rejected by the rig
```

IC-M710 的功率命令是 NMEA 风格的 `$PICOA,90,01,TXP,<1-3>*hh<CR><LF>`，**参数只接受 1~3**，
而 Hamlib 发出去的 `param` 是 **0**。

## 根因

`rigs/icmarine/icm710.c` 里 set 和 get 的换算不一致（0 基 vs 1 基）：

```c
/* icm710_set_level() —— 0~1 被乘 2，得到 0~2（0 基） */
case RIG_LEVEL_RFPOWER:
    value = (unsigned)(val.f * 2);
    ...
    priv->rfpwr = value;

/* icm710_get_level() —— 内部值除以 3，说明本该是 1/2/3 */
case RIG_LEVEL_RFPOWER:
    val->f = priv->rfpwr / 3.;
```

所以：

| UI 值 | 修前 `param` | 结果 | 修后 `param` |
|---|---|---|---|
| 0.33 | 0 |  rejected | 1 |
| 0.40 | 0 |  rejected | 1 |
| 0.59 | 1 |  | 2 |
| 1.00 | 2 | （但**永远到不了 3 档满功率**） | 3 |

也就是说，除了低档直接报错，**满档也只能到 2 档**。

## 修改

文件：`rigs/icmarine/icm710.c`（Hamlib 4.7.1）

```diff
     case RIG_LEVEL_RFPOWER:
-        value = (unsigned)(val.f * 2);
+        value = (unsigned)(val.f * 3.0 + 0.5);
+        if (value < 1) { value = 1; }
+        else if (value > 3) { value = 3; }
         SNPRINTF(lvlbuf, sizeof(lvlbuf), "%u", value);
         retval = icmarine_transaction(rig, CMD_RFPWR, lvlbuf, NULL);
```

映射变为 `0~1 → 1~3`（四舍五入并夹在 1~3），与 `get_level` 的 `/ 3.` 自洽。

## 文件

| 文件 | 说明 |
|---|---|
| `libhamlib.so.4` | 修补后的共享库（x86_64，Debian 13 trixie 编译，SONAME `libhamlib.so.4`） |
| `patch.diff` | 相对 Hamlib 4.7.1 的改动（见上） |

- 大小 / SHA256：`<填 sha256sum 输出>`
- 依赖：只有 `libm` / `libc`（`ldd libhamlib.so.4` 可验证）

## 使用（TX5DR / Docker）

1. 把 `libhamlib.so.4` 放到 compose 目录旁，例如 `./patched/libhamlib.so.4`；
2. 在 `docker-compose.yaml` 里给 tx5dr 服务加一条 bind mount：

```yaml
services:
  tx5dr:
    volumes:
      - ./patched/libhamlib.so.4:/app/node_modules/hamlib/prebuilds/linux-x64/libhamlib.so.4:ro
```

3. 重启：

```bash
docker compose up -d
# 确认加载的是修补后的文件（大小会变）
docker exec tx5dr-tx5dr-1 sh -c \
  'ldd /app/node_modules/hamlib/prebuilds/linux-x64/node.napi.node | grep hamlib; \
   ls -l /app/node_modules/hamlib/prebuilds/linux-x64/libhamlib.so.4'
```

> 路径 `/app/node_modules/hamlib/prebuilds/linux-x64/libhamlib.so.4` 对应 `boybook/tx-5dr`
> 镜像（npm `hamlib` 的 prebuilt）。其他安装方式请用
> `ldd node.napi.node | grep hamlib` 找到实际被加载的那个 `libhamlib.so.4` 再覆盖。

## 验证

UI 里把功率依次设为 低 / 中 / 满，抓日志：

```bash
docker logs -f --tail=0 tx5dr-tx5dr-1 2>&1 | grep -E "TXP|param=|rejected"
```

期望看到 `param=1` → `param=2` → `param=3`，且不再出现 `rejected`。

## 从源码编译

```bash
git clone --depth 1 -b 4.7.1 https://github.com/Hamlib/Hamlib.git
cd Hamlib
# 应用 patch.diff（或直接按上面「修改」一节改 rigs/icmarine/icm710.c）
patch -p1 < ../patch.diff

./autogen.sh
./configure --prefix=/usr --without-libusb --without-udev --without-cxx-binding
make -j$(nproc)
cp src/.libs/libhamlib.so.4.* ./libhamlib.so.4   # 产物
ldd ./libhamlib.so.4                            # 应只有 libm / libc
```

在 `debian:trixie` 容器里编译时，产物与 Debian 13（glibc 2.41）匹配。

## 兼容性 / 注意

- 平台：**x86_64**，glibc（Debian 13 trixie）。其他发行版/架构需自行重编。
- 仅修 `icm710.c`，测试机型 **IC-M710**；`icmarine.c` 的 `icmarine_set_level`（影响
  ICM-700PRO / 802 / 803）存在同样的 0 基偏移，**本构建未包含**对它的修改。
- 回滚：注释掉那条 volume 再 `docker compose up -d` 即可（原文件不会被改动）。

## License

本修补基于 [Hamlib](https://github.com/Hamlib/Hamlib) 4.7.1（LGPL-2.1-or-later），
按 LGPL 要求同时提供源码链接与改动说明（见 `patch.diff`）。
与 Hamlib 上游、Icom、TX5DR 均无隶属关系。

## 相关

- Hamlib: https://github.com/Hamlib/Hamlib
- node-hamlib（npm `hamlib`，boybook）: https://github.com/boybook/node-hamlib
- 相关上游问题：`icm710_set_level` RFPOWER 0 基 vs `get_level` /3 不一致
