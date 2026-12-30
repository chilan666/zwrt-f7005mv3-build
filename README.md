# zwrt-f7005mv3-build

ZTE F7005MV3 的 ZWRT 固件自动编译仓库（插件版）。

- 上游源码：[fxfall/ZWRT](https://github.com/fxfall/ZWRT) `next` 分支
- 每天北京时间 01:00 检查上游新提交，有更新才编译；也可手动触发（可强制重编）
- 按官方编译流程构建，带齐官方全部可选插件：
  zte-audit、zmesh、zte-iptv、prism、flowproxy、lumen、dae、mcfast、
  fwupdate、luci-app-lxc、luci-theme-aerowrt
- fwupdate 的 OTA 仓库已指向本仓库，可在路由器后台在线升级
- Release 附带固件、`.config`、manifest 和 `sha256sums.txt` 校验文件
