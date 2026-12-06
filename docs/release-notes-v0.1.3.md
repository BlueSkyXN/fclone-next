# fclone v0.1.3

- 内嵌 rclone core 从 v1.75.0 升级到 v1.76.0，上游签名标签对应提交 `e982ff36668f5130d94b4f70409babb3d964df42`。新增 `index` 命令、Dosya 和 Infomaniak kDrive 后端。完整改动见 [rclone v1.76.0 更新记录](https://rclone.org/changelog/#v1-76-0-2026-11-06)。
- 源码构建最低需要 Go 1.26。发布工作流采用 Go 1.27.4，修复标准库 `net/http` 的 [GO-2026-6859](https://pkg.go.dev/vuln/GO-2026-6859)。
- OpenTelemetry 依赖更新至 v1.47.0，修复属性长度限制可被绕过的问题。[GO-2026-6974](https://pkg.go.dev/vuln/GO-2026-6974)
- 自上次 fclone 发布以来，修复了 Google Drive 文件 ID 定位、Service Account 轮换和分片上传重试。上传过程中切换账号时，fclone 会用新账号重新建立上传会话。

正式安装包的 `fclone version` 显示 `fclone v0.1.3` 和 `rclone v1.76.0-DEV`。默认配置仍使用 `rclone.conf`。Linux、macOS 和 Windows 各提供 amd64 和 arm64 安装包，SHA-256 校验值见 `SHA256SUMS`。

## RC 使用限制

本版沿用 rclone 上游的远程控制（RC）行为。RC 默认关闭。启用时，请将监听范围限制在回环接口或受信任的管理网络。跨网络管理时启用身份验证和 TLS，仅允许受信任的管理员连接。

- 请求级过滤配置可以引用服务端本机的规则文件，解析错误可能带出文件内容。使用权限受限的系统账号运行服务，并由管理员管理规则文件。
- RC 提供静态文件并使用 Basic Auth 时，调试日志或打开浏览器失败的错误日志可能包含登录凭据。限制日志读取权限，对外分享前清除凭据。如果凭据已经进入共享日志，请更换相应口令。

更多部署说明见 [rclone RC 安全说明](https://rclone.org/rc/#security)。
