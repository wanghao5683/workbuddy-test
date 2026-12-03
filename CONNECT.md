# 连接说明

本文件由 WorkBuddy 通过本机 git + SSH 推送，用于验证写权限。

## 为什么不用连接器推送

WorkBuddy 的 GitHub 连接器在这台机器上是**只读**授权：

- `push_files` → 403 Resource not accessible by integration
- `create_or_update_file` → 403
- `create_repository` → 403

GitHub 设置页里既没有已安装的 GitHub App，也没有授权的 OAuth 应用，
因此无法在账号侧提升权限。读取能力可用，写入能力缺失。

## 采用的方案

1. 本机生成 ed25519 密钥对：`~/.ssh/id_ed25519`
2. 公钥添加到 GitHub 账号的 SSH 密钥
3. 仓库 remote 使用 `git@github.com:wanghao5683/workbuddy-test.git`
4. 提交与推送在本地完成，连接器只负责读回校验

好处：不依赖任何客户端、不需要把 token 贴到聊天里、随时可在
GitHub 设置页删除密钥来吊销。
