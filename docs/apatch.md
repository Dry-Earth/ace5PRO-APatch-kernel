# APatch 构建与刷入

本仓库新增了独立的 APatch 构建工作流：

```
.github/workflows/build-apatch.yml
```

它和原来的 SukiSU 工作流分开，**不会**把 `CONFIG_KSU` 编进内核，也不集成 SUSFS。

## 为什么 APatch 需要单独一条工作流

APatch 和 KernelSU / SukiSU 是两套不同的 root 方案：

| 方案 | root 代码在哪里 | 内核里要做什么 |
|---|---|---|
| KernelSU / SukiSU | 内核内置驱动（`CONFIG_KSU`） | 编译内核时把驱动编进去 |
| APatch | KernelPatch 在 `boot.img` 里注入 `kpimg` | 内核只需要 `CONFIG_KALLSYMS` / `CONFIG_KALLSYMS_ALL`，不需要 `CONFIG_KSU` |

因此 APatch 工作流做的是：

1. 按官方 LineageOS manifest 检出 kernel / modules / devicetrees；
2. 从同一次构建的官方 `boot.img` 提取真实 `.config`（含 BTF）；
3. 编译干净的 `Image`，保留 Droidspaces / cgroup limits / NTsync / TTL / NTFS3 / USB 串口 / BBR / nftables / NoMount；
4. 用 magiskboot 重打包 `boot.img`；
5. 可选：用官方 KernelPatch `kptools` + `kpimg` 预先注入 APatch；
6. 下载官方签名的 APatch 管理器 APK，发布 Release。

## 触发方式

### 自动：每天北京时间 12:00

工作流已加入定时任务：

```yaml
schedule:
  - cron: "0 4 * * *"   # 4:00 UTC = 12:00 北京时间
```

每次定时运行都会：

1. 取最新 LineageOS 24.0 nightly；
2. 取最新 APatch 管理器，并解析配套 KernelPatch；
3. 固定按“全开版”构建：
   `Droidspaces + cgroup limits + NTsync + extras + USB serial + BBR + nftables + NoMount`
4. `tag_suffix=-full`，自动发布 Release。

是否真的重新编译由 `resolve` 阶段的跳过逻辑决定：

- 最新 nightly 日期没变，且 APatch / KernelPatch 版本没变 → 跳过
- LineageOS 出了新 nightly → tag 日期变化，重新编译
- APatch 管理器更新 → 即使日期相同，也会重建并覆盖同 tag 的 `-full` Release

GitHub 的 `schedule` 使用 UTC，且高峰期可能有几分钟到几十分钟延迟；这里的 `0 4 * * *` 对应北京时间中午 12:00。

### 手动

Actions → **Build hummer kernel (LineageOS 24 + APatch)** → Run workflow。

手动触发时可以用下面的开关自定义；定时任务不读取这些开关，固定全开。

| 输入 | 默认 | 说明 |
|---|---|---|
| `build_date` | 空 | 例如 `20261127`；留空 = 最新 24.0 nightly |
| `manifest_url` | 空 | 直接贴 `.../full/hummer/20261127/build-manifest.xml` |
| `boot_img_url` | 空 | 直接贴官方 `.../boot.img`，会自动反推日期 / manifest |
| `apatch_ref` | 空 | APatch 管理器 tag；留空 = 官方 latest |
| `enable_droidspaces` | `true` | SYSVIPC kABI 补丁 + namespace / netfilter |
| `enable_ntsync` | `true` | `/dev/ntsync`（Wine / Proton / Winlator） |
| `enable_extras` | `true` | TTL target / NTFS3 |
| `enable_usb_serial` | `false` | CH341 / CP210x / PL2303 / FTDI（内置 `USB_SERIAL`） |
| `enable_bbr_default` | `false` | 默认 `bbr` + `fq` |
| `enable_nftables` | `false` | nftables，保持 `struct net` ABI |
| `enable_nomount` | `true` | 内核内建 NoMount（元模块仍需单独装） |
| `enable_cgroup_limits` | `false` | 实验：`CFS_BANDWIDTH` / `CGROUP_PIDS`（`--cpus` / `--pids-limit`）；必须配合 `tag_suffix` |
| `pre_patch_apatch` | `true` | 用 KernelPatch 预修补 `boot.img` |
| `tag_suffix` | 空 | 例如 `-apatch-test`；`*-test` 会发成 prerelease |
| `publish_release` | `true` | 是否创建 Release |
| `force` | `false` | 同 tag 的 Release 已存在也重编 |

工作流会按 APatch 管理器 tag 读取 `app/src/main/cpp/version`，自动解析出**与管理器完全配套**的 KernelPatch 版本，再下载对应的 `kptools-linux` / `kpimg-android`，不需要手动填版本号。

## 产物

| 产物 | 用途 |
|---|---|
| `boot-<日期>-apatch.img` | 我们编译的干净内核 boot，未注入 APatch；交给 APatch 管理器自行修补 |
| `boot-<日期>-apatch-prepatch.img` | 已用 KernelPatch 预注入 APatch 的 boot；可直接 fastboot 刷入 |
| `APatch-manager.apk` | 官方签名的最新 APatch 管理器 |
| `NTsync-perm.zip` / `BBR-enable.zip` / `LogBox.zip` | 辅助模块，APatch 的 APM 也可以安装 |
| `build-info.txt` / `kernel.config` / `stock.config` | 构建元数据和配置 |

`pre_patch_apatch=false` 时不会生成 `-prepatch.img`。

## 两种安装路线

### A. 预修补镜像（推荐，最省事）

```bash
fastboot flash boot boot-<日期>-apatch-prepatch.img
fastboot reboot
```

开机后安装 `APatch-manager.apk`。

预修补镜像**不写入 SuperKey**。APatch 新版本不再强制 SuperKey，而是校验管理器签名；内核会信任官方签名的 `me.bmax.apatch` 管理器。因此：

- 必须安装官方签名的 APatch 管理器；
- 不要安装重签名 / 调试版管理器，内核不会信任它；
- 也不要刷别人修补过的 `boot.img`。

### B. 未修补镜像（自定义 SuperKey / OTA）

```bash
fastboot flash boot boot-<日期>-apatch.img
fastboot reboot
```

然后在手机上打开 APatch 管理器：

1. 右上角修补按钮 → 选择一个启动镜像并修补；
2. 选择当前 `boot.img`（或工作流提供的干净 boot）；
3. 按需设置 SuperKey；
4. 修补并安装；
5. 重启。

这种方式适合想自己设置 SuperKey、或以后用 APatch 的 OTA 保留 root 流程。

## 验证 APatch 是否生效

```bash
# 内核配置（需要 root；也可以用工作流里的 apatch-ikconfig.txt 对照）
zcat /proc/config.gz | grep -E '^CONFIG_KALLSYMS=|^CONFIG_KALLSYMS_ALL='

# APatch / KernelPatch 信息
adb shell su -c 'cat /proc/kallsyms >/dev/null && echo kallsyms-ok'
```

更直接的验证：

- APatch 管理器能正常打开、授权 root；
- 管理器首页能看到 KernelPatch 版本；
- 刷入预修补镜像后，不输入 SuperKey 也能通过官方管理器获得 root（签名验证模式）；
- `dmesg | grep -i -E 'kernelpatch|kpimg|apatch'` 有对应启动日志。

## 注意事项

- APatch 只支持 ARM64，Android 内核 3.18–6.12；本项目是 6.6，符合要求。
- APatch 只修补 `boot`，不要修补 / 刷入 `init_boot`。
- APatch 与 KernelSU / SukiSU 不要同时使用；本工作流已显式检查 `CONFIG_KSU` 必须关闭。
- 预修补镜像没有 SuperKey，安全性依赖官方管理器签名；这是 APatch 新版本的默认模式。
- 刷前备份原厂 `boot.img`；回滚用官方同版本 boot。
- 本工作流默认手动触发，不自动跟 nightly。需要定时构建时，再给 `build-apatch.yml` 加 `schedule`。

## 验证记录

2026-12-03 的 `-test` 验证构建（Actions run `47131342143`，不发布 Release）：

- APatch 管理器：`11289`
- KernelPatch：`0.13.9`（从 APatch 的 `app/src/main/cpp/version` 自动解析）
- 预修补：`patched=true`，`root_superkey` 全 0（管理器签名验证模式）
- `boot-20261127-apatch.img` / `boot-20261127-apatch-prepatch.img` 均约 96 MB
- `kptools -f` 校验 `CONFIG_KALLSYMS=y` / `CONFIG_KALLSYMS_ALL=y` 通过
- 官方 APatch 管理器 APK sha256 校验通过

真机刷入后还需要确认：APatch 管理器能授权 root、模块可安装、重启后 root 保持。

2026-12-03 的“全开版”发布（Actions run `47138577060`）：

- Release tag：`lineage-24.0-20261127-hummer-apatch-full`
- 功能：Droidspaces + cgroup limits + NTsync + extras + USB serial + BBR + nftables + NoMount
- APatch 预修补：`patched=true`，`root_superkey` 全 0
- cgroup kABI、nftables ABI、KALLSYMS / KALLSYMS_ALL 校验全部通过
- 未启用 SUSFS / KernelSU

## CRC 检查

APatch 的 `kptools` 只往 kernel 末尾追加 `kpimg` 并改启动入口，**不会改变编译期导出的符号 CRC**；真正需要关注 CRC 的是全开配置里的 cgroup limits 和 nftables：

- cgroup：`CFS_BANDWIDTH` / `CGROUP_PIDS` 会改 `cfs_rq` / `cgroup_subsys_id`，必须配合 cgroup kABI 补丁
- nftables：`NF_TABLES` 会往 `struct net` 加字段，必须配合 `scripts/apply_nftables_netns_patch.py`

这两个补丁在现有 SukiSU 全开版上做过 `0 / 593` 模块 CRC 验证；APatch 工作流沿用同一套内核补丁，所以**构建期风险相同**。不过 APatch 全开版本身还没有用设备上的 593 个 `.ko` 做一遍最终对照。

建议：

1. 日常使用：全开版可以直接刷，先看 `dmesg` 有没有 `disagrees about version of symbol`；
2. 正式发布/长期使用：用 `crc-test.yml` 生成 `vmlinux-crc.txt`，再从手机拉 `/vendor_dlkm/lib/modules` + `/system_dlkm/lib/modules`，运行：

```bash
python3 scripts/compare_vmlinux_crc.py vmlinux-crc.txt <modules-root>
```

当前自动发布流程**不包含 CRC 门禁**。如果要把 CRC 做成发布前必过项，需要额外加一个 `vmlinux` 构建 + 对照任务。

## 相关链接

- APatch: https://github.com/bmax121/APatch
- APatch 文档: https://apatch.dev/zh_CN/install
- KernelPatch: https://github.com/bmax121/KernelPatch
