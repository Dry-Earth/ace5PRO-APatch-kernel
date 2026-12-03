# APatch 分支计划（WIP）

## 当前状态

- 本仓库是 `oneplus-sukisu-lineageos24` 的最新代码快照（单次提交，无历史）。
- 所有 GitHub Actions 已**手动禁用**，不会自动发布 SukiSU 内核。
- 代码目前仍是 SukiSU Nova + SUSFS 流程，尚未改成 APatch。

## APatch 的基本要求

APatch 依赖 **KernelPatch (kpatch)**，通过修补 `boot.img` 的 kernel 实现 root：

- 内核需要 `CONFIG_KALLSYMS=y`
- 最好有 `CONFIG_KALLSYMS_ALL=y`
- APatch 管理器选择 `boot.img` → 修补 → `fastboot flash boot`
- 通常不需要改内核源码；关键是 boot 镜像里的 kernel 能被 KP patch

当前内核配置已包含：

```text
CONFIG_KALLSYMS=y
CONFIG_KALLSYMS_ALL=y
```

## 关键冲突：SukiSU/SUSFS 与 APatch

APatch 和 SukiSU 是两套 root 方案：

- SukiSU 在 kernel 里内置自己的驱动
- APatch 用 KernelPatch 在 boot 镜像里注入
- 两者同时存在会冲突，不能直接把当前 `-sukisu-susfs` boot 拿去做 APatch

SUSFS 是 KernelSU/SukiSU 的隐藏增强，不是 APatch 官方组件。APatch 下要保留 SUSFS，需要额外的 KernelPatch/KPM/LKM 适配，不能直接复用当前 `CONFIG_KSU_SUSFS_*`。

## 推荐路线

### 第一阶段：干净的 APatch 内核

1. 去掉 SukiSU / SUSFS 构建步骤
2. 保留：
   - cgroup limits kABI
   - NTSync
   - nftables
   - TTL / NTFS3
   - USB serial
   - BBR
   - NoMount
3. 仍从官方 LineageOS manifest 解析 kernel / modules / devicetrees
4. 构建 `Image` + `boot.img` / AK3
5. 用户用 APatch 管理器修补 `boot.img`
6. 跑 CRC：目标 0/593

### 第二阶段：尝试 SUSFS

- 调研 APatch/KernelPatch 下的 SUSFS KPM 或 LKM 方案
- 不保证可行；失败则回退到 APatch 自带隐藏 + NoMount
- 任何方案都要：
  - CRC 0/593
  - 真机 APatch root、模块、隐藏验证
  - 不与 SukiSU 共存

## 注意

- 在 APatch 适配完成前，本仓库不发布内核 Release。
- 当前快照不要直接刷入；如已刷，回滚到对应官方 `boot.img`。
- APatch 管理器 APK 从官方 releases 获取。
