# zwrt-f7005mv3-build

ZTE F7005MV3 的 ZWRT 固件自动编译仓库（插件版）。

- 上游源码：[fxfall/ZWRT](https://github.com/fxfall/ZWRT) `master` 分支
- 每天北京时间 01:00 检查上游新提交，有更新才编译；也可手动触发（可强制重编）
- fwupdate 的 OTA 仓库已指向本仓库，可在路由器后台在线升级
- Release 附带固件、`.config`、manifest 和 `sha256sums.txt` 校验文件

## 内置可选插件

按官方[插件矩阵](https://github.com/fxfall/ZWRT/blob/master/docs/build-and-packages/packages-matrix.md)勾选以下插件（F7005MV3 无 Wi-Fi，不含 zmesh；不含 luci-app-lxc、luci-app-prism、luci-app-flowproxy）：

| 插件 | 作用 |
| :--- | :--- |
| `zte-audit` + `luci-app-zte-audit` | NPU 协同零轮询 L7 行为审计：未启用时零开销；启用后支持 TLS SNI（含后量子分片拼接）、HTTP Host、QUIC v1/v2 解密审计与持久化快照 |
| `luci-app-zte-iptv`（含 `zte-iptv-omcproxy`、`zte-iptv-msd`） | ZTE 全模式 IPTV 套件：IPTV 专网持久 PPPoE 拨号、纯二层桥接、A+B 混合口桥接、IGMP/MLD 组播代理，以及组播/FCC/RTSP 转 HTTP 单播（MSD Hub） |
| `luci-app-lumen` | 纯 C 轻量级边缘网关（Lumen）：集成 DDNS 动态域名、ACME 自动化 TLS 证书签发、反向代理、端口转发与系统安全入口 |
| `dae` | 基于 eBPF 的高性能透明代理核心 |
| `mcfast` | 基于 eBPF 的组播入口高速转发服务 |
| `fwupdate` + `luci-app-fwupdate` | GitHub Releases 固件新版本检测与在线一键升级工具（OTA 仓库指向本仓库） |
| `luci-theme-aerowrt` | AeroWRT 视觉主题 |
