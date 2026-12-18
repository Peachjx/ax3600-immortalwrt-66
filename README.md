# ax3600-immortalwrt-66（已废弃 / DEPRECATED）

> 此仓库是之前尝试用 **ImmortalWrt openwrt-24.10（内核 6.6）** 为 Xiaomi AX3600 编译固件失败的历史记录。**未刷机成功，不是当前在用的固件，也不再维护。**

## 当前正确方案

- 实际运行固件：**LiBwrt 25.12-SNAPSHOT**（内核 6.12，aarch64_cortex-a53，apk 包管理）。
- 校园网认证 / 多拨 / UA3F / 反检测 / DNS 故障转移等脚本与配置：<https://github.com/Peachjx/campus-router-toolkit>
- LiBwrt AX3600 固件镜像（factory / sysupgrade）：<https://github.com/Peachjx/campus-router-toolkit/tree/master/firmware>
- 含真实凭据的本地完整备份：`firmware_backup/20261218-ax3600-libwrt/`（仅本地，不上传）。

## 为什么废弃

ImmortalWrt 6.6 方案在 AX3600 上未能成功完成刷机 / 恢复，后续已回退到 LiBwrt。仓库中的 `ax3600.config` 与 `.github/workflows/build.yml.disabled` 仅作为失败实验的历史记录保留，**请勿用于刷机或据此重新编译**；原构建流程已改名为 `.disabled`，不会再触发自动构建。

## 请勿使用

- 不要刷此仓库任何历史产物；
- 不要恢复或重命名 `.github/workflows/build.yml.disabled`；
- 需要固件与脚本请前往 <https://github.com/Peachjx/campus-router-toolkit>。
