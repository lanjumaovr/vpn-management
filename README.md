# vpn-management · 在 Operit 中管理 Clash Meta

让 Operit 在访问 GitHub、下载资源或运行联网命令之前，先检查 Android 上的 Clash Meta，按需启动 VPN。也可以直接让助手检查连接或停止代理。

这是一个 [Operit Skill（v2）](./SKILL.md)，不是独立的 VPN 客户端。它提供操作步骤，不包含节点、订阅或账号。

## 安装

1. 在 Android 上安装并配置 Clash Meta for Android（包名 `com.github.metacubex.clash.meta`）。手动连接一次，完成系统 VPN 授权，确认配置可用。
2. 将本仓库根目录的 [`SKILL.md`](./SKILL.md) 保存到以下位置。若从 ZIP 解压，请把目录名改为 `vpn-management`，不要多嵌套一层。

   ```text
   /sdcard/Download/Operit/skills/vpn-management/SKILL.md
   ```

3. 在 Operit 的技能列表中启用 `vpn-management`。启用 `system_tools` 和 `super_admin`；通知检测需要通知读取权限，Shell 操作需要可用的 Shizuku、ADB Shell 或等效权限。

## 试一试

| 目的 | 可以对 Operit 说 |
| --- | --- |
| 连接并验证 | 帮我启动 Clash Meta，确认 GitHub 能否访问。 |
| 先检查再下载 | 下载这个 GitHub 项目的 README，如果代理已连接就不要重复启动。 |
| 停止 | 关闭 Clash Meta 并检查是否断开，不要切换 Wi-Fi。 |

## 工作方式与注意事项

- **触发范围**：技能包含关键词和工具调用规则。提到 VPN、GitHub 等关键词，或使用浏览器工具时，都可能触发连接检查和自动启动。
- **启动**：优先发送 `START_CLASH` Intent，失败时尝试 Shell。系统可能要求手动确认授权。
- **验证**：轮询通知，必要时检查进程或测试网络。进程存在不代表隧道可用，网页能打开也不代表流量一定经过 VPN。需要确认分流时，请在 Clash 中核对目标域名的连接记录。
- **停止**：会强制停止 Clash Meta，当前连接可能中断。原版还包含短暂关闭再打开 Wi-Fi 的备用步骤；使用无线调试、文件传输或远程连接时请避免执行该步骤。

完整触发规则、命令和排查表见 [SKILL.md](./SKILL.md)。
