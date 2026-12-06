# fclone 待发布变更

- 内嵌 rclone core 从 v1.75.0 升级到 v1.76.0，上游签名标签对应提交 `e982ff36668f5130d94b4f70409babb3d964df42`。新增 `index` 命令、Dosya 和 Infomaniak kDrive 后端。完整改动见 [rclone v1.76.0 更新记录](https://rclone.org/changelog/#v1-76-0-2026-11-06)。
- 源码构建最低需要 Go 1.26。发布工作流采用 Go 1.27.4，修复标准库 `net/http` 的 [GO-2026-6859](https://pkg.go.dev/vuln/GO-2026-6859)。
- OpenTelemetry 依赖更新至 v1.47.0，修复属性长度限制可被绕过的问题。[GO-2026-6974](https://pkg.go.dev/vuln/GO-2026-6974)
- 自上次 fclone 发布以来，修复了 Google Drive 文件 ID 定位、Service Account 轮换和分片上传重试。上传过程中切换账号时，fclone 会用新账号重新建立上传会话。
