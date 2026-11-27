# NOTEYOU v0.1.0 — Release 说明 + 分享 Checklist

> 用途：GitHub Release 正文、Facebook / 社群发帖，直接复制粘贴。  
> 版本：`0.1.0`（Pre-release）  
> 平台：Windows x64  
> 安装包（本地构建产物参考）：
>
> - `NOTEYOU_0.1.0_x64-setup.exe`（NSIS）
> - `NOTEYOU_0.1.0_x64_en-US.msi`（MSI）
>
> 公开链接（按你实际仓库调整）：
>
> - Releases：https://github.com/oksite/noteyou/releases  
> - 仓库：https://github.com/oksite/noteyou  
> - 截图：`doc/dark.jpg`、`doc/light.jpg`

---

## 一、GitHub Release 正文（中文，推荐默认）

**建议设置：**

- Tag：`v0.1.0`
- Release title：`NOTEYOU v0.1.0 — Windows 预览版`
- 勾选：**Set as a pre-release**
- 上传附件：
  - `NOTEYOU_0.1.0_x64-setup.exe`
  - `NOTEYOU_0.1.0_x64_en-US.msi`

**正文（复制下方整块）：**

```markdown
## NOTEYOU v0.1.0（Pre-release）

本地优先的 Markdown 桌面编辑器。无需账号，没有云同步，文档以普通 `.md` / `.markdown` 文件保存在本地。

> ⚠️ 当前为个人开发者维护的早期预览版，功能和数据结构仍可能调整。使用前请备份重要文档。

### 下载（Windows x64）

| 文件 | 说明 |
| --- | --- |
| `NOTEYOU_0.1.0_x64-setup.exe` | NSIS 安装程序（推荐） |
| `NOTEYOU_0.1.0_x64_en-US.msi` | MSI 安装包 |

**系统要求**

- Windows x64
- Microsoft Edge WebView2 Runtime（现代 Windows 通常已预装）

### 这个版本能做什么

**文件与文件夹**

- 树形管理文件夹和 Markdown 文档
- 新建 / 重命名 / 删除文件或文件夹
- 多级文件夹展开与折叠
- 按名称筛选文件树
- 同一目录内拖拽排序，顺序可持久保存
- 状态栏显示当前实际存储位置

**Markdown 编辑**

- CodeMirror 6 + Markdown 语法高亮
- 多标签打开文档
- 编辑 / 分栏 / 预览三种视图
- 支持 GFM、表格、代码块、链接、列表等
- 标题、加粗、斜体、链接、列表快捷插入
- 停止输入约 1.2 秒后自动保存；支持 `Ctrl + S`
- 关闭未保存标签前确认

**界面**

- 中文 / 英文即时切换
- 亮色 / 暗色主题
- 自动记住语言与主题偏好
- Windows 原生标题栏主题同步

### 隐私与安全

- 不需要账号，不上传文档，不收集遥测
- 仅读写工作区内的 `.md` / `.markdown` 文件
- 拒绝路径穿越与不安全路径
- Markdown 预览 HTML 经 DOMPurify 清理

### 数据存在哪里

- 优先：可执行文件旁的 `NOTEYOU/DB/`
- 若安装目录不可写：回退到系统应用数据目录
- 状态栏会显示当前完整路径
- 排序信息保存在工作区隐藏文件 `.noteyou-order.json`
- 文档本身仍是普通 Markdown 文件，可用其他编辑器打开

### 当前限制

- 仅提供 Windows x64 预构建版本
- 文件树不会自动监听外部变化，需手动刷新
- 拖拽排序仅限同一目录
- 暂无全文搜索、编辑/预览滚动同步
- 窗口大小和位置暂未持久化

### 反馈

欢迎通过 GitHub Issues 反馈问题与建议。  
项目主页：https://github.com/oksite/noteyou
```

---

## 二、GitHub Release 正文（English）

**Suggested settings:**

- Tag: `v0.1.0`
- Title: `NOTEYOU v0.1.0 — Windows Pre-release`
- Mark as **pre-release**
- Attach: `.exe` + `.msi`

**Body:**

```markdown
## NOTEYOU v0.1.0 (Pre-release)

A local-first Markdown desktop editor. No account, no cloud sync — documents are plain `.md` / `.markdown` files on your computer.

> ⚠️ Early preview maintained by an individual developer. Features and data structures may change. Please back up important documents before use.

### Download (Windows x64)

| File | Notes |
| --- | --- |
| `NOTEYOU_0.1.0_x64-setup.exe` | NSIS installer (recommended) |
| `NOTEYOU_0.1.0_x64_en-US.msi` | MSI package |

**Requirements**

- Windows x64
- Microsoft Edge WebView2 Runtime (usually preinstalled on modern Windows)

### What's included

- File tree: create / rename / delete, nested folders, name filter
- Same-folder drag reorder (persisted)
- Multi-tab Markdown editor (CodeMirror 6)
- Edit / split / preview modes
- GFM, tables, code blocks, links, lists
- Auto-save ~1.2s after typing stops; `Ctrl + S` manual save
- Chinese / English UI; light / dark themes
- Status bar shows actual storage path

### Privacy

- No account, no upload, no telemetry
- Only `.md` / `.markdown` inside the workspace
- Path traversal blocked; preview HTML sanitized

### Known limitations

- Windows x64 only
- No external file-change watching (manual refresh)
- Drag reorder is same-folder only
- No full-text search yet
- No editor/preview scroll sync
- Window size/position not persisted

### Feedback

Please open GitHub Issues for bugs and feature requests.  
https://github.com/oksite/noteyou
```

---

## 三、Facebook / 社群发帖文案

### A. 中文 · 个人动态 / 朋友圈风格

```text
我做了一个本地 Markdown 笔记软件：NOTEYOU

不需要注册账号，没有云同步。
文档就是你电脑上的普通 .md 文件，用别的编辑器也能直接打开。

这版已经有：
• 文件夹树 + 多标签
• 编辑 / 分栏 / 预览
• 中英文界面、亮暗主题
• 自动保存，数据只留在本地

目前是 Windows 预览版（个人开发，功能还会迭代）
使用前请备份重要文档。

下载：https://github.com/oksite/noteyou/releases
项目：https://github.com/oksite/noteyou

欢迎试用，也欢迎直接甩 bug 😅
```

**配图建议：** `doc/dark.jpg` + `doc/light.jpg`（至少 1 张）

---

### B. 中文 · 小组 / 求反馈风格（少硬广）

```text
【独立开发 · 求反馈】NOTEYOU — 本地优先 Markdown 桌面编辑器

做这个的原因很简单：
想把笔记存成普通 Markdown 文件，不想绑定账号和云同步。

当前 v0.1.0 预览版（Windows x64）：
- 文件树管理 + 多标签
- 编辑 / 分栏 / 预览
- 中英双语、亮暗主题
- 本地存储，无遥测

已知限制：仅 Windows、暂无全文搜索、文件树不自动监听外部变化。

如果你也在找「隐私友好 / 本地文件」的笔记工具，欢迎试试并告诉我哪里不好用：
https://github.com/oksite/noteyou/releases
```

---

### C. English · Indie / Show-your-project

```text
I built a local-first Markdown desktop editor: NOTEYOU

No account. No cloud. Just plain .md files on your machine.

v0.1.0 preview (Windows x64):
• File tree + multi-tabs
• Edit / split / preview
• EN/ZH UI, light & dark themes
• Auto-save, local-only storage

It's an early pre-release — please back up important docs.
Feedback welcome!

Download: https://github.com/oksite/noteyou/releases
Repo: https://github.com/oksite/noteyou
```

---

### D. 短版（适合评论区 / 二次转发）

```text
NOTEYOU：本地 Markdown 编辑器，无账号无云同步，Windows 预览版可下：
https://github.com/oksite/noteyou/releases
```

---

## 四、发布前 Checklist（打勾用）

### A. 构建与安装包

- [ ] `npm test` 通过
- [ ] `cd src-tauri && cargo test` 通过（如有 Rust 测试）
- [ ] `npm run tauri build` 成功
- [ ] 得到并核对文件名：
  - [ ] `NOTEYOU_0.1.0_x64-setup.exe`
  - [ ] `NOTEYOU_0.1.0_x64_en-US.msi`
- [ ] 在干净 Windows 上试装一次（或本机卸载后重装）
- [ ] 启动后能：新建 md、编辑、自动保存、切换主题/语言、分栏预览
- [ ] 状态栏路径显示正常，工作区文件可被其他编辑器打开

### B. GitHub Release

- [ ] 推送代码到远程主分支
- [ ] 打 tag：`v0.1.0`（或与 `tauri.conf.json` / `package.json` 版本一致）
- [ ] 创建 Release，标题清晰，勾选 **Pre-release**
- [ ] 粘贴上方中文或英文 Release 正文
- [ ] 上传 `.exe` 与 `.msi`
- [ ] 用无痕/另一浏览器打开 Release 页，确认下载链接可用
- [ ] README 中的下载链接仍指向正确 Releases 地址

### C. 素材与表述

- [ ] 准备截图：`doc/dark.jpg`、`doc/light.jpg`（建议再补 1 张主界面全景）
- [ ] 文案已写明：**Windows only / Pre-release / 请备份**
- [ ] 文案已写明：**无账号、本地文件、无云同步**
- [ ] 反馈入口明确：GitHub Issues
- [ ] 链接统一（不要中文帖贴英文失效地址）

### D. Facebook / 社群发布

- [ ] 先在 **个人账号** 发一条（带截图 + 下载链接）
- [ ] 检查链接可点、预览图是否需要自己上传截图（GitHub 链接预览常不稳定）
- [ ] 选 2～3 个相关小组转发（遵守组规，优先用「求反馈」文案）
- [ ] 可选：录 15–30 秒演示（新建文件 → 编辑 → 分栏预览 → 切换暗色）发 Reels
- [ ] 可选：创建 Facebook Page，头像用 `src-tauri/icons/icon.png`，封面用界面截图
- [ ] 发布后 24 小时内回复评论与 Issues

### E. 发布后 48 小时

- [ ] 收集安装失败 / WebView2 相关反馈
- [ ] 核对防病毒误报（如有，在 Release 备注里说明来源与校验方式）
- [ ] 把高频问题补进 README 或下一版 Release notes
- [ ] 记下下一版优先修复项（搜索、文件监听、跨文件夹拖拽等）

---

## 五、一分钟发布顺序（照着做）

1. 本地构建并自测安装包  
2. 创建 GitHub Pre-release，上传 `.exe` / `.msi`，粘贴 **第一节** 正文  
3. 确认 Release 页下载正常  
4. Facebook 个人帖：上传截图 + 粘贴 **第三节 A**  
5. 转发到 1～2 个小组：用 **第三节 B**  
6. 有余力再发英文帖：**第三节 C**  
7. 盯评论与 Issues，当天回复  

---

## 六、可选：Release 校验信息模板

发布时可在 GitHub Release 末尾追加（把哈希换成你本机计算结果）：

```markdown
### Checksums (SHA256)

```text
# 在安装包所在目录执行（PowerShell）：
# Get-FileHash .\NOTEYOU_0.1.0_x64-setup.exe -Algorithm SHA256
# Get-FileHash .\NOTEYOU_0.1.0_x64_en-US.msi -Algorithm SHA256

NOTEYOU_0.1.0_x64-setup.exe  <粘贴哈希>
NOTEYOU_0.1.0_x64_en-US.msi  <粘贴哈希>
```
```

PowerShell 计算示例：

```powershell
Get-FileHash .\NOTEYOU_0.1.0_x64-setup.exe -Algorithm SHA256
Get-FileHash .\NOTEYOU_0.1.0_x64_en-US.msi -Algorithm SHA256
```

---

## 七、链接速查

| 用途 | URL |
| --- | --- |
| 下载 | https://github.com/oksite/noteyou/releases |
| 仓库 | https://github.com/oksite/noteyou |
| 反馈 | https://github.com/oksite/noteyou/issues |

> 若你的公开仓库实际是 `oksite/noteyou-code`，发布前全局替换上述链接即可。
