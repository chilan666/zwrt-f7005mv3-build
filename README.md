# zwrt-f7005mv3-build

ZTE F7005MV3 的 ZWRT 固件自动编译仓库（插件版）。

- 上游源码：[fxfall/ZWRT](https://github.com/fxfall/ZWRT) `master` 分支
- 每天北京时间 01:00 检查上游新提交，有更新才编译；也可手动触发（可强制重编）
- 按官方编译流程构建，带齐官方可选插件（F7005MV3 无 Wi-Fi，不含 zmesh；
  不含 luci-app-lxc）：
  zte-audit、zte-iptv、prism、flowproxy、lumen、dae、mcfast、
  fwupdate、luci-theme-aerowrt
- fwupdate 的 OTA 仓库已指向本仓库，可在路由器后台在线升级
- Release 附带固件、`.config`、manifest 和 `sha256sums.txt` 校验文件
