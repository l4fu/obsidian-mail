# 📧 Mail as Notes（Ob-Mail）发布说明

## v1.4.4（2026-12-08）—— 插件目录审查 Error 清零

针对社区评审自动扫描的两项 **Error** 整改（阻断上架项）：

**Error（已修复）**
- 阅读器 HTML 渲染不再使用 `innerHTML` 赋值：改用 DOMParser 解析清理后通过 DOM 节点迁移（`appendChild`）渲染，杜绝不安全 innerHTML
- 移除全部 `createEl('style')` 注入：reset 样式移入 `styles.css`（`.obmail-html-wrapper` 静态规则）；每封邮件的作用域 CSS 改用构造式样式表 `CSSStyleSheet` + `document.adoptedStyleSheets`（构造式样式表在 Obsidian 环境可用，替代被禁的 style 元素），视图关闭时自动清理
- 新增 `versions.json` 版本映射（1.4.0–1.4.4 → minAppVersion 1.11.4）

**本次一并修复（符合 Obsidian 工程规范）**
- 全部 `setTimeout`/`clearTimeout` 改为 `window.*` 系列（弹出窗口兼容）
- DOM 回调参数不再返回 Promise：openBox 异步流程重构为同步回调 + `void` 显式执行
- 字符类正则移除不必要的 `\[` 转义
- README 补充 Privacy & Data Handling（网络仅连用户配置的 IMAP/SMTP、无遥测、Keychain 存储凭证、Vault 枚举仅在索引重建/存量修复时触发、附件经 fs 落盘说明、备份建议）

**Warning（存量延期项，不阻断发布，详见 docs/ANALYSIS.md §6.2）**
- 大范围 `any` 类型收敛、floating promise 显式化、声明式设置 API `getSettingDefinitions()`、console 日志精简

## v1.4.3（2026-12-08）—— 超大邮件正文可读 + 内联图片修复

**超大邮件附件（仅正文收取模式）**
- 整封超过阈值（默认 10MB）的邮件不再整封下载，改为 BODYSTRUCTURE 定位正文段后仅取正文；≤2MB 的小附件段（如 Foxmail cid: 内联图）仍随正文补取并合成 multipart 入库，正文图片不再裂图
- 笔记 frontmatter 记录 `largeAttachment`/`pendingAttachmentNames`/`uid`（IMAP UID），列表显示附件图标，正文附「## 大附件（未下载）」清单
- 阅读区「下载大附件」按钮、收件箱右键菜单、命令面板「下载已跳过的超大邮件」均可补下载；无 uid frontmatter 的存量笔记自动按 Message-ID 检索定位
- 「下载大附件」为原地更新既有笔记（附件区替换为真实链接、移除 frontmatter 标识），不新建重复笔记

**内联图片修复**
- 新增命令「修复笔记中的内联图片（cid: 引用）」：扫描全库含 cid: 的邮件笔记，按 Message-ID 检索服务器取回邮件，把正文图片引用替换为 data URI（兼容 Foxmail 的 `cid:_Foxmail.N@<guid>` 前缀形式）
- 收取路径 `inlineCidImages` 同步支持前缀归一匹配

**其它（v1.4.2 以来累计）**
- 收件/回复/转发/发送全链路支持 HTML 表格（表格邮件优先保存 HTML 版；回复转发转 GFM 管道表；撰写时管道表转 HTML 发送；支持 Excel/网页直接粘贴表格）
- 高级搜索新增「正文内容」条件（惰性加载正文文本并缓存）；列表行、邮件头、文档正文命中的搜索词高亮
- 「## 附件」区改为 Obsidian 原生 Markdown 链接，可点击打开
- 邮件 HTML 的 `<style>` 块清理（CSS 加作用域前缀、读取/保存双路径剥离、存量笔记修复命令），避免污染 Obsidian 全局字体

> 发布已自动化：推送与 `manifest.json` 版本一致的 tag 后，`.github/workflows/release.yml` 会构建插件并创建 GitHub Release（上传 `main.js`/`manifest.json`/`styles.css` 三个资产）。

## v1.4.2（2026-09-09）—— 二次审查修复与 GitHub Actions 自动发布

针对插件目录二次审查（Sep 9, 2026 / commit 9d58b3b）的整改，阻断上架的 **Error 已全部清零**；发布改为 GitHub Actions 全自动（tag 1.4.1 已占用，本版以 1.4.2 发布）。

**Error（阻断上架项，已全部清零）**
- Release 资产自动化：新增 `.github/workflows/release.yml`，推送与 `manifest.json` 版本一致的 tag 后自动构建并创建 GitHub Release，仅上传 `main.js`/`manifest.json`/`styles.css` 三个资产（构建产物不入库、不再附带 zip）
- manifest 移除被判定为未知字段的 `repo`（仓库信息由插件目录侧维护，勿放回）

**Warning（已修复）**
- README 更名为大写 `README.md`（审查脚本按该文件名读取英文说明；内容已含英文段落）
- CSS lint：移除 2 处 `!important`（提高选择器特异性替代）与 11 处 `:has()`（编辑器标题改用 `.HyperMD-header-1`，附件卡片网格等装饰规则移除，附件在预览中回退普通列表形态）
- 依赖漏洞：`npm overrides` 将 imap → utf7 的传递依赖 `semver` 固定为 5.7.2（npm audit 归零，且规避 audit 建议的 breaking 降级）

**延期项（Warning/Recommendation，同 v1.4.1，详见 docs/ANALYSIS.md §6.2）**
- 大范围 `any` / `no-unsafe-*` / `no-explicit-any` 类型收敛、`console` 日志精简、floating promise 显式化、声明式设置 API `getSettingDefinitions()`

> 发布已自动化：推送与 `manifest.json` 版本一致的 tag 后，`.github/workflows/release.yml` 会构建插件并创建 GitHub Release（上传 `main.js`/`manifest.json`/`styles.css` 三个资产）。

## v1.4.1（2026-09-08）—— 插件目录审查合规整改

针对 Obsidian 官方插件目录自动审查结果（fix.txt）的整改。构建、tsc 类型检查（exit 0）与 31 项解析器单测均通过。

**Error（阻断上架项，已全部修复）**
- manifest：插件 ID 统一为 `ob-mail-client`；名称去除 “Obsidian” 商标改为 **Mail as Notes**；描述改写为英文并以句号结尾
- 新增 `LICENSE`（MIT）
- 设置页 9 处分节标题由 `createEl('h2'/'h4')` 改为 `new Setting(...).setName(...).setHeading()`；账户名标签由 `h3` 改为 `span`
- 约 36 处内联 `style` 赋值迁移到 `styles/foxmail-email.css` 的 CSS 类
- 邮件作用域 CSS 注入由创建 `<style>` 元素改为 `CSSStyleSheet` + `adoptedStyleSheets`
- README 增补英文说明

**Warning（尽量修复）**
- `builtin-modules` 依赖替换为 Node 内置 `module.builtinModules`
- 升级存在漏洞 advisory 的依赖（nodemailer/mailparser/esbuild 等）
- `vault.trash()` → `fileManager.trashFile()`；`setTimeout` → `window.setTimeout`；`require()` → 静态 `import`
- `prefer-create-el`：`document.createElement` → `createDiv/createSpan`
- 移除多余正则转义与未使用变量（basePath/from/fromMatch）；tsconfig 增加 `skipLibCheck`

**延期项（Warning/Recommendation，详见 docs/ANALYSIS.md）**
- 大范围 `any` / `no-unsafe-*` / `no-explicit-any` 类型收敛
- `console` 日志精简、floating promise 显式化
- 声明式设置 API `getSettingDefinitions()`（1.13.0+）

---

# 📧 v1.4.0 发布说明

---

## 📦 发布信息

| 项目 | 详情 |
|------|------|
| **版本号** | 1.4.0 |
| **发布日期** | 2026-08-22 |
| **最低 Obsidian 版本** | 1.11.4 |
| **插件类型** | Desktop Only |
| **包大小** | 1.4 MB（压缩）/ 5.1 MB（未压缩） |

---

## ✨ 核心功能

### 1. Keychain 密码管理 🔒
- ✅ 集成 Obsidian Keychain API（≥1.11.4）
- ✅ 安全存储 IMAP/SMTP 密码，避免明文存储
- ✅ 自动降级机制（兼容旧版本 Obsidian）
- ✅ SecretComponent UI 密钥选择器

### 2. HTML 邮件安全显示 📧
- ✅ **Markdown 模式**（默认）：转换为易读的 Markdown 格式
- ✅ **格式化 HTML 模式**：美化源码，安全查看
- ✅ 自动移除脚本和危险内容
- ✅ 不下载远程资源，保护隐私

### 3. CSS 元数据驱动渲染 🎨
- ✅ 基于 `frontmatter.cssclasses` 标识邮件笔记
- ✅ 使用 `data-property-cssclasses` 属性选择器精确作用域
- ✅ 样式完全隔离，不影响其他笔记
- ✅ Foxmail 风格专业美化

### 4. 邮件核心功能 📬
- ✅ IMAP 邮件收取（支持多账户）
- ✅ SMTP 邮件发送（含签名）
- ✅ 自动同步（默认 5 分钟间隔，可配置）
- ✅ 附件下载与管理
- ✅ 代理服务器支持

---

## 📋 更新日志

### v1.4.0 (2026-08-22) - 当前版本

#### 新增功能：附件拖拽与批量粘贴增强 📎
- ✅ 写信页支持拖拽添加附件：从系统文件管理器拖入文件即可成为附件，也支持从 Obsidian 文件列表拖入 Vault 内文件（兼容 [[wiki 链接]] 形式）
- ✅ 拖入时整个写信页虚线高亮反馈，放下后提示已添加数量与失败项；附件区空态常驻显示拖放引导提示
- ✅ 批量粘贴收件人增强：地址解析新增制表符分隔（支持 Excel「姓名+邮箱」两列直接复制），粘贴后反馈「已添加 N 个、去重 X 个、忽略 Y 个无效条目」
- ✅ 文件选择器与拖拽共用同一附件读取通道，单项失败不影响其他文件

#### 一致性修复
- ✅ 移除 `addStylesheet()` 手动 `fs.readFileSync` 加载 styles.css 的脆弱逻辑，改由 Obsidian 自动加载插件目录样式（同步清理 onunload 中的手动移除逻辑）
- ✅ `MarkdownView` 统一复用顶部导入，消除 `require('obsidian')` 重复引用
- ✅ 修正安装说明中过时的发布包名称引用，发布信息与当前版本对齐
- ✅ 同步 test_note 开发库中滞后的插件 manifest（1.0.0 → 1.4.0）

### v1.3.1 (2026-08-19)

#### 修复：内嵌 HTML 邮件渲染
- ✅ 修复 `<style type="text/css">` 块污染正文的问题：转换前剥离 style/script/head/注释，CSS 文本不再泄露到正文
- ✅ 修复表格等原始 HTML 行因缩进被 Markdown 当作代码块显示源码的问题：转换前去除标签行缩进，Obsidian 可直接渲染表格
- ✅ 格式化 HTML 模式同步移除 style 标签
- ✅ 新增命令「重新收取邮件（重新解析已下载邮件）」：旧邮件删除后可强制重新解析，应用新的 HTML 清理逻辑

### v1.3.0 (2026-08-19)

#### 新增功能
- ✅ 收件人粘贴识别：直接粘贴 `姓名<邮箱>` 列表（逗号/分号/换行任意分隔，中英文符号均可），自动解析、去重、规范化为统一格式
- ✅ 粘贴的新地址自动存入联系人列表（带姓名），后续输入可自动补全；同时写入账户联系人文件
- ✅ 地址解析器新增换行符分隔支持

#### 结构整理
- ✅ src/main.ts 顶部新增代码结构索引注释（工具/解析/类型/视图/插件类/邮件操作 六段式）
- ✅ 全功能自检：9 个发件入口均统一走写信标签页；命令、Ribbon 图标、视图入口齐全
- ✅ 单元测试扩充至 18 个用例（含粘贴格式、混合分隔符），全部通过

### v1.2.0 (2026-08-19)

#### 新增：写信标签页（替代弹窗）
- ✅ 所有发件入口（新建/回复/回复全部/转发/作为附件转发/从草稿发送）统一在 Obsidian 新标签页中打开写信视图，不再使用弹窗，点到外部不会丢失内容
- ✅ 写信视图：Foxmail 风格字段布局（发件账户/收件人/抄送/密送/主题/正文），收件人支持 姓名<邮箱> 格式与联系人自动补全
- ✅ 关闭保护：内容被修改且未发送时，关闭标签页会询问「保存草稿 / 不保存 / 取消」
- ✅ 从草稿打开的写信页，保存草稿时更新原文件而非新建，避免草稿堆积
- ✅ 附件列表可视化管理（添加/移除、大小显示），发送成功后自动关闭标签页
- ✅ 移除旧的 SendEmailModal/EnhancedModal 弹窗代码（约 1400 行）

### v1.1.2 (2026-08-19)

#### 修复
- ✅ 修复邮件操作按钮栏重复出现多次的问题（改为视图级注入，每个标签页唯一，固定在笔记顶部）
- ✅ 按钮栏位置调整到笔记属性/正文之上（.view-content 顶部）
- ✅ 自定义 CSS/JS 类名统一改为 `obmail-` 前缀，避免与 Obsidian 内置元素冲突

### v1.1.1 (2026-08-19)

#### 新增功能
- ✅ 邮件笔记顶部操作按钮栏：打开邮件笔记（阅读模式/实时预览）时，顶部自动出现「回复 / 回复全部 / 转发 / 作为附件转发 / 标记为垃圾邮件」按钮（吸顶显示）
- ✅ 作为附件转发：将原邮件笔记文件作为附件发送（Foxmail 同名功能）
- ✅ 标记为垃圾邮件：确认后移动到账户下「垃圾邮件」文件夹并更新状态；Foxmail 视图文件夹树新增垃圾邮件目录
- ✅ 新增命令：「作为附件转发邮件」「标记为垃圾邮件」

### v1.1.0 (2026-08-19)

#### 新增功能：Foxmail 风格邮件客户端视图 📨
- ✅ 三栏布局：左侧账户/文件夹树（收件箱/已发送/草稿箱 + 未读角标）｜中间邮件列表｜右侧阅读窗格
- ✅ 工具栏：收取 / 写邮件 / 回复 / 全部回复 / 转发 / 标记已读未读 / 删除
- ✅ 邮件列表：未读加粗、附件回形针标识、Foxmail 日期分组格式（今天显示时刻）
- ✅ 阅读窗格：Foxmail 风格邮件头（主题/发件人/收件人/时间）+ Markdown 正文渲染
- ✅ 单击预览自动标记已读，双击在标签页中打开笔记
- ✅ 实时搜索（主题/发件人/收件人）
- ✅ Vault 变化自动刷新视图，收取邮件后自动更新
- 入口：左侧 Ribbon「打开邮件客户端」图标，或命令面板「打开邮件客户端（Foxmail 风格）」

#### 修复问题
- ✅ 修复收件人输入不支持 `姓名<邮箱>` 格式（如 `张三<zhangsan@example.com>`），新增健壮地址解析器，兼容中英文逗号/分号分隔、引号名称，并增加邮箱格式校验
- ✅ 修复转发邮件时附件未正确读取（只带无法访问的 Vault 链接）：现改为多级路径解析加载真实附件文件并作为 SMTP 附件发送，同时从转发正文中剔除附件链接
- ✅ 回复/转发/回复全部改用 Foxmail 风格原始邮件引用块（发件人/发送时间/收件人/主题）
- ✅ 回复全部不再包含自己的邮箱地址
- ✅ 修复收取邮件时的异步竞态：去重列表与计数在所有邮件解析完成后才保存
- ✅ 联系人采集保留发件人/收件人真实姓名（原来只存邮箱前缀）

### v1.0.6 (2026-04-02)

#### 新增功能
- ✅ 基于元数据的 CSS 样式标识系统
- ✅ 动态添加/移除 `data-property-cssclasses` 属性
- ✅ 样式完全隔离机制

#### 修复问题
- ✅ 修复 CSS 作用域泄漏问题（issue #3）
- ✅ 修复 Keychain API 方法调用错误
- ✅ 修复 Keychain API 属性名错误（`secrets` → `secretStorage`）

#### 改进优化
- ✅ 移除自动添加 body 类的逻辑
- ✅ 改用属性选择器检测 frontmatter
- ✅ 简化代码逻辑，提高性能

### v1.0.5 (2026-04-02)
- ✅ 修复 CSS 作用域泄漏
- ✅ 移除全局选择器
- ✅ CSS 变量局部化

### v1.0.4 (2026-04-02)
- ✅ 修复 Keychain API 方法错误
- ✅ 移除不存在的 `isEnabled()` 调用
- ✅ 直接使用 `getSecret()` 检测密钥

### v1.0.3 (2026-04-02)
- ✅ 修复 Keychain API 属性名错误
- ✅ `secrets` → `secretStorage`
- ✅ 支持 Obsidian 1.11.4+

### v1.0.2 (2026-04-02)
- ✅ 新增 HTML 邮件安全显示功能
- ✅ 支持 Markdown 转换模式
- ✅ 支持格式化 HTML 模式
- ✅ 添加 HTML 显示模式设置选项

### v1.0.1 (2026-04-02)
- ✅ Keychain 向后兼容改进
- ✅ 自动降级机制
- ✅ 支持旧版本 Obsidian

### v1.0.0 (2026-04-02)
- ✅ 初始版本发布
- ✅ 集成 Obsidian Keychain
- ✅ 基本邮件收发功能

---

## 🚀 安装方法

### 方法一：手动安装（推荐）

1. 从发布页下载最新发布包（包含 `main.js`、`manifest.json`、`styles.css`）
2. 解压到 `{Vault}/.obsidian/plugins/obsidian-mail/`
3. 重启 Obsidian
4. 在「第三方插件」中启用

### 方法二：开发环境

```bash
git clone <repository-url>
cd obsidian-mail
npm install
npm run build
cp main.js styles.css manifest.json <vault>/.obsidian/plugins/obsidian-mail/
```

---

## ⚙️ 配置指南

### 1. 邮件账户设置

```yaml
账户名称：工作邮箱
邮箱地址：your.email@example.com
IMAP 服务器：imap.example.com（端口：993）
SMTP 服务器：smtp.example.com（端口：587）
用户名：your.email@example.com
密码：从 Keychain 选择或新建
```

### 2. Keychain 配置（推荐）

```
Obsidian 设置 → Keychain → 启用 Keychain
设置主密码（可选）
回到插件设置 → 在密码字段选择密钥
```

### 3. HTML 显示模式

```
Obsidian 设置 → Ob-Mail → HTML 邮件显示模式
选项：
- 转换为 Markdown（推荐）
- 格式化 HTML 源码（安全查看）
```

### 4. 邮件样式标识

在邮件笔记的 frontmatter 中添加：
```yaml
---
type: 邮件笔记
cssclasses:
  - email-note
---
```

---

## 📖 使用说明

### 收取邮件
- **手动收取**：点击工具栏按钮 → 选择账户
- **自动同步**：每 5 分钟自动同步（可配置）

### 发送邮件
- 点击「发送邮件」命令 → 填写内容 → 添加附件 → 发送

### 回复邮件
- 打开邮件笔记 → 点击「回复」按钮 → 编辑后发送

---

## 🔧 技术规格

### 系统要求
- **Obsidian**: ≥ 1.11.4
- **Node.js**: ≥ 16.x
- **平台**: Windows, macOS, Linux

### 依赖项

```json
{
  "obsidian": "^1.11.4",
  "imap": "^0.8.19",
  "nodemailer": "^6.9.1",
  "mailparser": "^3.4.0",
  "html-to-markdown": "^1.0.0",
  "proxy-agent": "^6.5.0"
}
```

---

## 📝 常见问题

### Q: Keychain 不可用怎么办？
A: 如果 Obsidian < 1.11.4，会自动使用备用密码。建议升级到最新版。

### Q: CSS 样式没有生效？
A: 检查 frontmatter 是否包含 `cssclasses: email-note`，重新打开邮件笔记。

### Q: HTML 邮件显示为源码？
A: 这是正常的安全显示模式，可在设置中切换为「转换为 Markdown」模式。

---

## 🐛 已知问题

当前版本无已知严重问题。

---

## 📞 支持与反馈

如有问题或建议：
1. 查看项目文档
2. 提交 Issue
3. 联系作者

---

## 📄 许可证

MIT License

---

## 🎉 致谢

感谢所有使用和支持本插件的用户！

---

**最后更新**: 2026-08-22  
**版本**: 1.4.0  
**状态**: ✅ 稳定版本  
**质量等级**: 生产就绪 (Production Ready)
