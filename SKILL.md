---
name: vpn-management
description: 通过 Intent 直接控制 Clash Meta VPN 代理的启动/停止/状态检查。适用于需要访问外网或管理代理时，AI 必须强制执行本技能。
description_en: Control Clash Meta VPN proxy via Intent. Mandatory for AI when foreign website access or proxy management is required.
context: fork
skills: []
allowed-tools:
  - system_tools:execute_intent
  - system_tools:get_notifications
  - super_admin:shell
hooks: {}
---

# VPN 管理操作规范

> **实测版本 v2** - 基于多轮测试持续优化

## 触发条件（AI 必读）

**当 AI 检测到以下任何场景时，必须【立即且自动】启动 VPN，严禁先尝试访问再判断：**

### 🔴 强制触发场景
1. **关键词命中**：用户提到 "GitHub"、"Google"、"YouTube"、"Twitter"、"VPN"、"翻墙"、"代理"、"国外/海外/外国网站" 等。
2. **工具调用**：
   - 使用 `browser` 工具访问任何网页。
   - 使用 `visit_web` 访问非国内域名。
   - 使用 `google_search`、`tavily`、`duckduckgo`、`better_bing_search` 等境外搜索工具。
   - 使用 `download_file` 从 GitHub、HuggingFace 等境外域名下载。
   - 使用 `foreign-site-auth` 进行外国网站登录。
3. **终端操作**：在 `super_admin:terminal` 中执行需要访问境外网络的 `curl`、`npm install` (非镜像)、`git clone` 等。

### 🟢 国内白名单（无需 VPN）
- **搜索引擎**：`baidu.com`、`sogou.com`、`quark.cn`。
- **API/服务**：智谱AI (`bigmodel.cn`)、高德地图、12306、国内 CDN。
- **系统工具**：`operit_editor:*`、`system_tools:*`、`use_package`、本地文件操作。

---

## 执行流程（实测优化 v2）

```mermaid
flowchart TD
    A[检测到境外需求] --> B[查询当前状态]
    B --> C{VPN 状态}
    C -->|已连接| D[跳过启动]
    C -->|未连接| E[启动 VPN]
    C -->|未知| E
    E --> F{启动方式}
    F -->|Intent| G[执行 Intent START]
    F -->|失败| H[执行 Shell 备用方案]
    G --> I[轮询检测 3 次]
    H --> I
    I -->|通知出现| J[连接成功]
    I -->|通知未出现| K[检查进程状态]
    K -->|进程存在| J
    K -->|进程不存在| L[网络验证]
    L -->|可访问境外| J
    L -->|无法访问| M[报错通知用户]
    J --> N[执行原操作]
    N --> O[需要停止?]
    O -->|是| P[force-stop 停止]
    O -->|否| Q[保持连接]
    P --> R[验证断开]
    R -->|已断开| S[任务结束]
    R -->|仍连接| T[防重启干扰]
    T --> R
```

---

## 一、状态查询（前置必读）

**启动前必须先查询状态，避免重复启动：**

```bash
# 方案 A：检查进程（最可靠）
super_admin:shell
command: "ps -A | grep clash"

# 方案 B：检查通知
system_tools:get_notifications
filter: "clash"
max_results: 20
```

**判定逻辑**：
```
if ps 找到 com.github.metacubex.clash.meta → 已连接
if 通知有 com.github.metacubex.clash.meta + "Bytes/s" → 已连接
if 通知有 android + "已连接到 Clash" → 已连接
else → 未连接/异常
```

---

## 二、启动 VPN

### 首选方案 (Intent)
```bash
system_tools:execute_intent
action: "com.github.metacubex.clash.meta.action.START_CLASH"
flags: [268697600]
# 268697600 = 0x10000010
# FLAG_ACTIVITY_NEW_TASK | FLAG_ACTIVITY_NO_USER_ACTION
```

### 备用方案（Intent 失败时使用）
```bash
super_admin:shell
command: "am start -n com.github.metacubex.clash.meta/com.github.kr328.clash.ExternalControlActivity -a com.github.metacubex.clash.meta.action.START_CLASH -f 0x10000000 --activity-no-user-action"
```

---

## 三、连接状态监测（双重保障）

> ⚠️ **通知可能不出现，必须使用进程检测作为备用**

### 3.1 轮询通知（主要方式）
```
最大轮询次数: 3
轮询间隔: 1秒
总超时: 3秒
```

**判定成功条件** (满足其一)：
1. `com.github.metacubex.clash.meta` 通知包含流量信息 (Bytes/s↑ Bytes/s↓)
2. `android` 通知包含 "已连接到 Clash"

### 3.2 进程检测（备用方式）
如果通知轮询失败，使用进程检测：
```bash
super_admin:shell
command: "ps -A | grep clash"
```
**判定成功条件**：输出包含 `com.github.metacubex.clash.meta`

### 3.3 网络验证（最终兜底）
如果以上都未确认，进行实际网络访问测试：
```bash
visit_web
url: "https://www.google.com"
```
**判定成功条件**：返回 Google 页面内容

### 3.4 完整判定逻辑（伪代码）
```
for i in range(3):
    if 通知有 Bytes/s 或 "已连接到 Clash":
        return CONNECTED

if ps 找到 clash 进程:
    return CONNECTED

if visit_web 能访问 Google:
    return CONNECTED

return TIMEOUT
```

---

## 四、停止 VPN

### 首选方案 (force-stop)
```bash
super_admin:shell
command: "am force-stop com.github.metacubex.clash.meta"
```

### 防自动重启干扰（若 force-stop 后又自动连接）
```bash
super_admin:shell
command: "svc wifi disable && sleep 1 && svc wifi enable && am force-stop com.github.metacubex.clash.meta"
```

### 完整停止流程
```
START → force-stop → 验证进程消失 →
  ├─ 进程消失 → END
  └─ 仍存在 → 防重启干扰 → 验证 → END
```

---

## 五、验证断开

执行停止后，必须验证：

```bash
# 检查进程
super_admin:shell
command: "ps -A | grep clash"

# 检查通知
system_tools:get_notifications
filter: "clash"
```

**断开成功标志**：
- 进程不存在（ps 无输出）
- 无 `com.github.metacubex.clash.meta` 通知

---

## 六、故障排查

### 启动问题

| 现象 | 原因 | 解决方案 |
|------|------|----------|
| Intent 返回成功但未启动 | 系统拦截 | 使用备用方案 (`am start`) |
| 启动后无通知 | 通知延迟/被屏蔽 | 使用进程检测验证 |
| 启动后立即停止 | VPN 权限被撤销 | 检查 Clash 后台是否被杀 |
| 全部验证超时 | Clash 配置错误/网络问题 | 手动检查 Clash 主应用 |

### 停止问题

| 现象 | 原因 | 解决方案 |
|------|------|----------|
| force-stop 后又启动 | Clash 开启了自动重连 | 执行防重启干扰流程 |
| 多次重启无法停止 | 系统省电策略限制 | 尝试 `svc wifi disable` |

### 网络问题

| 现象 | 原因 | 解决方案 |
|------|------|----------|
| 终端无法联网 | 容器网络未走 VPN | 检查 VPN 是否为 TUN 模式 |
| 部分网站无法访问 | DNS 污染 | 在 Clash 中配置 DoH/DoT |
| 速度很慢 | 节点质量问题 | 切换节点 |

---

## ⚠️ 禁令

| 禁止行为 | 原因 |
|----------|------|
| ❌ 先尝试访问 → 失败 → 再开 VPN | 浪费时间且易报错 |
| ❌ 打开 Clash Meta 主界面 | 会导致用户界面跳转 |
| ❌ 通过禁用/挂起应用组件停止 | 会导致快捷键失效 |
| ❌ 使用 `type: "broadcast"` 启动 | 无效 |
| ❌ 使用固定 `sleep` 等待连接 | 必须轮询 + 进程检测 |
| ❌ 仅依赖通知判断连接状态 | **通知可能不出现** |

---

## 快速参考

```
┌──────────────────────────────────────────────────────────┐
│  VPN 管理快速参考 v2                                        │
├──────────────────────────────────────────────────────────┤
│  查询状态: ps -A | grep clash 或 get_notifications        │
│  启动: Intent START_CLASH → 失败则 am start 备用          │
│  验证连接: 通知 → 进程 → 网络测试（三重保障）              │
│  停止: am force-stop com.github.metacubex.clash.meta      │
│  验证断开: ps 无进程 + 无 Clash 通知                       │
│  超时: 通知轮询 3次 → 进程检测 → 网络验证                  │
└──────────────────────────────────────────────────────────┘
```