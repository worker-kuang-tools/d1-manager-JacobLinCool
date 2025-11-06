# D1 Manager Cloudflare 部署指南

## 目录

- [项目概述](#项目概述)
- [快速开始](#快速开始)
- [前置准备](#前置准备)
- [方式一：Cloudflare Pages Dashboard 部署（推荐）](#方式一cloudflare-pages-dashboard-部署推荐)
- [方式二：Wrangler CLI 命令行部署](#方式二wrangler-cli-命令行部署)
- [部署后配置](#部署后配置)
- [常见问题与故障排除](#常见问题与故障排除)
- [更新和维护](#更新和维护)
- [项目架构说明](#项目架构说明)

---

## 项目概述

**项目名称**: D1 Manager
**项目类型**: Cloudflare D1 数据库管理工具
**技术栈**: SvelteKit + Cloudflare Pages + Cloudflare D1
**部署平台**: Cloudflare Pages
**部署项目名称**: d1-manager-JacobLinCool

D1 Manager 是一个为 Cloudflare D1 设计的 Web UI 和 API 工具，提供友好的数据库、数据表和记录管理界面，支持 SQL 查询、语义查询（使用 OpenAI API 或 Cloudflare AI）、数据编辑等功能。

### 重要说明：关于 D1 数据库

**D1 Manager 本身是一个管理工具，不是数据库。** 在使用 D1 Manager 之前，您需要理解以下关键概念：

#### 两种使用场景

**场景一：为 D1 Manager 创建专用的测试数据库**

如果您是第一次使用，或者想要一个测试环境，您可以为 D1 Manager 创建一个专用的新数据库：

- **数据库名称**: `d1-manager-jacoblincool`
- **用途**: 作为 D1 Manager 的演示和测试数据库
- **特点**: 这是一个空数据库，您可以在其中创建表、插入数据，用于学习和测试 D1 Manager 的各种功能

**场景二：绑定您已有的 D1 数据库**

如果您已经有运行中的 D1 数据库（例如用于其他项目的数据库），您可以直接将这些数据库绑定到 D1 Manager：

- **用途**: 使用 D1 Manager 来管理您现有的生产或开发数据库
- **优势**: 可以通过友好的 Web 界面查看和管理您的现有数据
- **灵活性**: D1 Manager 支持同时绑定和管理多个数据库

#### 推荐的部署方式

**对于初次使用者**，我们建议：
1. **先创建一个专用的测试数据库** `d1-manager-jacoblincool`
2. 将这个测试数据库绑定到 D1 Manager
3. 熟悉 D1 Manager 的功能后，再考虑绑定您的生产数据库

**对于有经验的用户**：
- 可以直接绑定您已有的 D1 数据库
- 可以同时绑定多个数据库（测试库、开发库、生产库等）

> **提示**: 本指南将同时介绍这两种场景的操作步骤。

---

## 快速开始

### 部署流程概览

无论您选择哪种使用场景，完整的部署流程包括以下主要步骤：

```
1. 准备 GitHub 仓库（Fork 项目）
   ↓
2. 登录 Cloudflare Dashboard
   ↓
3. 创建或确认 D1 数据库
   ├─ 选项 A: 创建新数据库 d1-manager-jacoblincool（推荐初次使用）
   ├─ 选项 B: 使用已有数据库
   └─ 选项 C: 同时使用多个数据库
   ↓
4. 创建 Cloudflare Pages 项目（项目名：d1-manager-JacobLinCool）
   ↓
5. 连接 GitHub 仓库并配置构建设置
   ↓
6. 部署项目
   ↓
7. 绑定 D1 数据库到 Pages 项目（关键步骤！）
   ↓
8. 重新部署使绑定生效
   ↓
9. 访问和使用 D1 Manager
   ↓
10. （可选）配置访问控制、语义查询等高级功能
```

### 预计时间

- **方式一（Dashboard）**: 15-20 分钟
- **方式二（CLI）**: 10-15 分钟（需要本地开发环境）

### 关键概念速记

| 概念 | 说明 |
|------|------|
| **D1 Manager** | 一个用于管理 Cloudflare D1 数据库的 Web 工具（本项目） |
| **Cloudflare Pages** | 托管 D1 Manager 应用的平台 |
| **D1 数据库** | 您要管理的实际数据库（需要创建或已有） |
| **项目名称** | `d1-manager-JacobLinCool` |
| **测试数据库名** | `d1-manager-jacoblincool`（建议初次使用时创建） |
| **数据库绑定** | 将 D1 数据库连接到 D1 Manager 的过程（必须！） |

---

## 前置准备

### 1. 必需账号和工具

- **Cloudflare 账号**：已有（如您所述）
- **GitHub 账号**：用于托管代码仓库
- **本地开发环境**：
  - Node.js（建议 v18 或更高版本）
  - pnpm（包管理器，项目使用 pnpm@10.10.0）
  - Git

### 2. Cloudflare 账号信息

部署过程中您需要使用：
- **Cloudflare 账号邮箱**
- **Cloudflare 账号密码**
- **Cloudflare API Token**（用于命令行部署，可选）

---

## 部署方式

D1 Manager 支持两种部署方式：

1. **方式一：通过 Cloudflare Pages Dashboard 部署**（推荐新手）
2. **方式二：通过 Wrangler CLI 命令行部署**（推荐有经验的开发者）

---

## 方式一：Cloudflare Pages Dashboard 部署（推荐）

### 步骤 1：准备 GitHub 仓库

1. **Fork 项目到您的 GitHub 账号**
   - 访问原项目地址：https://github.com/JacobLinCool/d1-manager
   - 点击页面右上角的 `Fork` 按钮
   - 选择您的 GitHub 账号，创建 Fork

2. **（可选）克隆到本地进行自定义**
   ```bash
   git clone https://github.com/您的用户名/d1-manager.git
   cd d1-manager
   ```

### 步骤 2：登录 Cloudflare Dashboard

1. 访问 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 使用您的 **Cloudflare 账号邮箱** 和 **密码** 登录

### 步骤 3：创建或确认 D1 数据库

在这一步，您需要决定使用哪种方式：

#### 选项 A：创建新的测试数据库（推荐初次使用）

如果您是第一次使用 D1 Manager，建议创建一个专用的测试数据库：

1. 在左侧菜单中选择 **Workers & Pages**
2. 点击顶部的 **D1 SQL Database** 标签
3. 点击 **Create database** 按钮
4. 输入数据库名称：**`d1-manager-jacoblincool`**
5. 点击 **Create** 创建数据库
6. 创建成功后，您会看到数据库列表中出现了 `d1-manager-jacoblincool`

![创建数据库示例](https://via.placeholder.com/800x400?text=Create+D1+Database)

#### 选项 B：使用已有的数据库

如果您已经有 D1 数据库，想用 D1 Manager 来管理：

1. 在左侧菜单中选择 **Workers & Pages**
2. 点击顶部的 **D1 SQL Database** 标签
3. 查看您现有的数据库列表
4. 记录您想要绑定的数据库名称（稍后在步骤 9 中使用）

#### 选项 C：同时使用多个数据库

D1 Manager 支持同时管理多个数据库，您可以：

1. 创建新的测试数据库 `d1-manager-jacoblincool`
2. 同时绑定您已有的其他数据库（如 `production-db`、`dev-db` 等）
3. 在步骤 9 中，您可以为每个数据库创建独立的绑定

> **重要提示**：
> - 数据库创建后是空的，需要您手动创建表和数据
> - 一个 D1 Manager 可以管理多个数据库
> - 如果您暂时没有数据，建议创建测试数据库 `d1-manager-jacoblincool` 来体验功能

### 步骤 4：创建 Cloudflare Pages 项目

1. 在 Cloudflare Dashboard 中，进入 **Workers & Pages**
2. 点击 **Create application** 按钮
3. 选择 **Pages** 标签
4. 点击 **Connect to Git** 按钮

### 步骤 5：连接 GitHub 仓库

1. **授权 GitHub**：
   - 首次使用需要授权 Cloudflare 访问您的 GitHub 账号
   - 点击 **Connect GitHub**
   - 在弹出的窗口中登录 GitHub 并授权

2. **选择仓库**：
   - 在仓库列表中找到 `d1-manager`（您 Fork 的仓库）
   - 点击仓库名称旁的 **Begin setup** 按钮

### 步骤 6：配置构建设置

在项目配置页面，填写以下信息：

| 配置项 | 值 |
|--------|-----|
| **Project name** | `d1-manager-JacobLinCool` |
| **Production branch** | `main` |
| **Framework preset** | **SvelteKit** |
| **Build command** | `npm run build` 或 `pnpm build` |
| **Build output directory** | `.svelte-kit/cloudflare` |
| **Root directory** | （留空） |

> **注意**：如果使用 pnpm，Cloudflare Pages 会自动检测并使用 pnpm。

### 步骤 7：配置环境变量（可选）

如果您需要使用**语义查询功能**（Semantic Query），需要配置以下环境变量：

1. 展开 **Environment variables** 部分
2. 添加以下变量（根据需要选择）：

**使用 OpenAI API：**
- `OPENAI_API_KEY`：您的 OpenAI API 密钥
- `OPENAI_API_URL`：（可选）OpenAI API 地址，默认为官方地址
- `OPENAI_MODEL`：（可选）使用的模型，默认为 `gpt-4.1-mini`

**其他可选变量：**
- `SHOW_INTERNAL_TABLES`：设置为 `true` 可以在 UI 中显示内部表（`sqlite_*` 和 `d1_*`）

> **提示**：环境变量也可以在项目创建后，在 Pages 项目的 Settings > Environment variables 中添加。

### 步骤 8：开始部署

1. 点击 **Save and Deploy** 按钮
2. Cloudflare 将开始构建和部署您的项目
3. 等待构建完成（通常需要 2-5 分钟）
4. 构建成功后，您会看到项目的访问地址（例如：`https://d1-manager-jacoblincool.pages.dev`）

### 步骤 9：绑定 D1 数据库

**这是最关键的步骤！** 没有绑定数据库，D1 Manager 将无法工作。

#### 绑定步骤

1. 在 Pages 项目页面，点击 **Settings** 标签
2. 在左侧菜单中选择 **Functions**
3. 滚动到 **D1 database bindings** 部分
4. 点击 **Add binding** 按钮

#### 绑定示例

**如果您创建了测试数据库 `d1-manager-jacoblincool`**：

| 配置项 | 值 | 说明 |
|--------|-----|------|
| **Variable name** | `DB` | 这将在 D1 Manager UI 中显示为 `default` |
| **D1 database** | `d1-manager-jacoblincool` | 选择您刚创建的测试数据库 |

点击 **Save** 保存绑定。

**如果您要绑定已有的数据库**：

假设您有一个名为 `my-production-db` 的数据库：

| 配置项 | 值 | 说明 |
|--------|-----|------|
| **Variable name** | `DB` | 这将在 D1 Manager UI 中显示为 `default` |
| **D1 database** | `my-production-db` | 选择您已有的数据库 |

点击 **Save** 保存绑定。

#### 绑定多个数据库（可选）

D1 Manager 支持同时管理多个数据库。例如，您可以同时绑定测试库和生产库：

**第一个绑定（测试数据库）**：
- **Variable name**: `DB`
- **D1 database**: `d1-manager-jacoblincool`
- **显示名称**: 在 UI 中显示为 `default`

**第二个绑定（生产数据库）**：
- **Variable name**: `DB_production`
- **D1 database**: `my-production-db`
- **显示名称**: 在 UI 中显示为 `production`

**第三个绑定（开发数据库）**：
- **Variable name**: `DB_dev`
- **D1 database**: `my-dev-db`
- **显示名称**: 在 UI 中显示为 `dev`

#### 变量命名规则

- 变量名必须以 `DB` 开头
- `DB` → 在 UI 中显示为 `default`
- `DB_xxx` → 在 UI 中显示为 `xxx`（例如：`DB_test` → `test`）
- 使用下划线分隔（例如：`DB_my_database` → `my_database`）

> **重要提示**：
> - 至少需要绑定一个数据库，否则 D1 Manager 无法工作
> - 绑定后需要重新部署才能生效（见步骤 10）
> - 可以随时添加或删除数据库绑定

### 步骤 10：触发重新部署

绑定数据库后，需要重新部署以使更改生效：

1. 进入 **Deployments** 标签
2. 找到最新的部署记录
3. 点击右侧的三个点（···）
4. 选择 **Retry deployment**
5. 等待重新部署完成

### 步骤 11：访问和使用

1. 部署成功后，访问您的项目地址：`https://d1-manager-jacoblincool.pages.dev`
2. 您应该能看到 D1 Manager 的界面
3. 左侧会显示您绑定的数据库列表

### 步骤 12：配置访问控制（强烈推荐）

为了保护您的数据库管理界面，建议使用 **Cloudflare Access** 限制访问。

#### 理解 Cloudflare Pages 的 URL 类型

在配置访问控制之前，您需要了解 Cloudflare Pages 有两种类型的 URL：

| URL 类型 | 示例 | 说明 | 触发条件 |
|---------|------|------|---------|
| **生产环境 URL** | `https://d1-manager-jacoblincool.pages.dev` | 主要的生产环境访问地址 | 推送到主分支（main）时自动部署 |
| **预览环境 URL** | `https://9fd3a590.d1-manager-jacoblincool.pages.dev` | 预览部署的临时地址，带随机前缀 | 推送到其他分支或创建 PR 时自动部署 |

> **重要提醒**：预览环境 URL 的前缀（如 `9fd3a590`）是随机生成的，每次预览部署都会不同。

#### 为什么需要同时保护两种 URL？

**常见问题**：配置 Access 后，访问 `https://d1-manager-jacoblincool.pages.dev` 需要邮箱验证，但访问 `https://9fd3a590.d1-manager-jacoblincool.pages.dev` 却不需要？

**原因**：您可能只配置了保护生产环境的 URL，而没有保护预览环境的 URL。预览环境的 URL 同样可以访问您的数据库，存在安全风险！

#### 配置步骤：同时保护生产和预览环境

按照以下步骤配置 Cloudflare Access，确保所有 URL 都受到保护：

**第 1 步：进入 Zero Trust Dashboard**

1. 在 Cloudflare Dashboard 左侧菜单中选择 **Zero Trust**
2. 进入 **Access > Applications**
3. 点击 **Add an application** 按钮

**第 2 步：选择应用类型**

1. 选择 **Self-hosted** 应用类型
2. 点击 **Next**

**第 3 步：配置应用程序基本信息**

1. **Application name**：`D1 Manager`
2. **Session duration**：`24 hours`（可根据需要调整）
3. 在 **Application domain** 部分，配置需要保护的域名

**第 4 步：添加域名规则（关键！）**

这一步非常重要，需要同时保护生产和预览环境：

**方法一：使用通配符保护所有子域名（推荐）**

| 配置项 | 值 |
|--------|-----|
| **Subdomain** | `*` |
| **Domain** | `d1-manager-jacoblincool.pages.dev` |

这将保护：
- ✅ `https://d1-manager-jacoblincool.pages.dev`（生产环境）
- ✅ `https://9fd3a590.d1-manager-jacoblincool.pages.dev`（预览环境）
- ✅ 所有未来的预览部署

**方法二：分别添加多个域名**

如果只想保护特定的 URL，可以添加多个域名：

1. 点击 **Add domain** 添加第一个：
   - **Subdomain**：留空
   - **Domain**：`d1-manager-jacoblincool.pages.dev`

2. 再次点击 **Add domain** 添加预览域名：
   - **Subdomain**：`9fd3a590`（您实际的预览前缀）
   - **Domain**：`d1-manager-jacoblincool.pages.dev`

> **推荐使用方法一（通配符）**，因为每次预览部署的前缀都会变化。

**第 5 步：配置路径（可选）**

如果需要保护整个网站，**Path** 保持默认或设置为 `/`

**第 6 步：配置访问策略**

1. 点击 **Next** 进入策略配置
2. **Policy name**：`Allow myself`
3. **Action**：`Allow`
4. 在 **Configure rules** 部分：
   - **Selector**：选择 `Emails`
   - **Value**：输入您的邮箱地址（例如：`your-email@example.com`）
5. 如果需要允许多个邮箱访问，点击 **Add include** 继续添加

**第 7 步：完成配置**

1. 点击 **Next** 审核配置
2. 点击 **Add application** 完成创建

#### 验证配置

配置完成后，进行以下验证：

1. **清除浏览器缓存和 Cookie**（重要！）
2. 访问生产环境 URL：`https://d1-manager-jacoblincool.pages.dev`
   - 应该看到 Cloudflare Access 登录页面
   - 输入您配置的邮箱
   - 检查邮箱获取验证码
   - 输入验证码后可以访问
3. 访问预览环境 URL：`https://xxxxxxxx.d1-manager-jacoblincool.pages.dev`
   - 同样应该看到登录页面
   - 如果不需要登录，说明配置有问题

#### 配置示例截图说明

**正确的配置应该是这样的**：

```
Application domain:
  *.d1-manager-jacoblincool.pages.dev

Path:
  /

Include:
  Emails: your-email@example.com
```

#### 如何关闭预览环境的公开访问？

如果您不需要预览环境，可以在 Pages 项目设置中关闭：

1. 进入您的 Pages 项目 `d1-manager-JacobLinCool`
2. 进入 **Settings** 标签
3. 找到 **Preview deployments** 部分
4. 选择 **None** 禁用预览部署

但这样会失去预览功能的便利性，不推荐。

#### 高级配置：基于邮箱域名的访问控制

如果您想允许整个组织的成员访问（例如所有 `@example.com` 的邮箱）：

1. 在策略配置中，**Selector** 选择 `Emails ending in`
2. **Value** 输入：`example.com`
3. 这样所有 `xxx@example.com` 的邮箱都可以访问

#### 常见问题

**Q1：配置后仍然可以无需登录访问预览 URL？**

A：请检查：
- 是否使用了通配符 `*` 保护所有子域名？
- 是否清除了浏览器缓存和 Cookie？
- Access 配置是否已生效（可能需要几分钟）？

**Q2：验证码邮件没有收到？**

A：请检查：
- 邮箱地址是否输入正确？
- 检查垃圾邮件文件夹
- 确认 Cloudflare Access 有发送邮件的权限

**Q3：每次访问都需要验证码太麻烦？**

A：可以调整 **Session duration**：
- 设置为 `24 hours` 或更长（如 `168 hours` = 7 天）
- 这样在会话有效期内不需要重复验证

**Q4：如何添加多个团队成员？**

A：在策略配置中：
- 多次点击 **Add include**
- 为每个成员添加一个 Email 规则
- 或者使用 Cloudflare Access 的 Group 功能

> **安全提醒**：
> - 务必使用通配符 `*` 保护所有子域名，否则预览环境仍然可以公开访问
> - 定期检查 Access 日志，监控异常访问
> - 不要在生产数据库上使用无保护的预览环境

---

## 方式二：Wrangler CLI 命令行部署

### 步骤 1：安装 Wrangler CLI

```bash
# 使用 npm 全局安装
npm install -g wrangler

# 或者使用 pnpm
pnpm add -g wrangler
```

### 步骤 2：登录 Cloudflare 账号

```bash
wrangler login
```

这将打开浏览器窗口，要求您登录 Cloudflare 账号并授权 Wrangler。

### 步骤 3：克隆项目到本地

```bash
# 克隆您的仓库
git clone https://github.com/您的用户名/d1-manager.git
cd d1-manager
```

### 步骤 4：安装依赖

```bash
# 使用 pnpm 安装依赖
pnpm install
```

### 步骤 5：构建项目

```bash
pnpm build
```

构建完成后，`.svelte-kit/cloudflare` 目录将包含部署所需的文件。

### 步骤 6：部署到 Cloudflare Pages

```bash
# 使用项目中已配置的部署脚本
pnpm upload

# 或者手动使用 wrangler 命令
wrangler pages deploy --project-name d1-manager-JacobLinCool .svelte-kit/cloudflare
```

> **注意**：首次部署时，Wrangler 会提示您创建新项目，确认即可。

### 步骤 7：创建和绑定 D1 数据库

#### 创建 D1 数据库

根据您的需求选择创建数据库的方式：

**选项 A：创建测试数据库**

```bash
# 创建专用的测试数据库
wrangler d1 create d1-manager-jacoblincool

# 输出示例：
# ✅ Successfully created DB 'd1-manager-jacoblincool'
#
# [[d1_databases]]
# binding = "DB"
# database_name = "d1-manager-jacoblincool"
# database_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

# 记录返回的数据库 ID，后续可能需要
```

**选项 B：使用已有数据库**

```bash
# 列出您现有的所有 D1 数据库
wrangler d1 list

# 输出示例：
# ┌──────────────────────┬──────────────────────────────────────┐
# │ Name                 │ ID                                   │
# ├──────────────────────┼──────────────────────────────────────┤
# │ my-production-db     │ xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx │
# │ my-dev-db            │ yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy │
# └──────────────────────┴──────────────────────────────────────┘

# 记录您想要绑定的数据库名称
```

**选项 C：创建多个数据库**

```bash
# 创建测试数据库
wrangler d1 create d1-manager-jacoblincool

# 创建其他数据库（如果需要）
wrangler d1 create my-test-db
wrangler d1 create my-dev-db
```

#### 绑定数据库到 Pages 项目

由于 Wrangler CLI 部署 Pages 项目时无法直接绑定 D1 数据库，您需要通过 Dashboard 进行绑定：

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 进入 **Workers & Pages**
3. 找到 `d1-manager-JacobLinCool` 项目
4. 按照**方式一的步骤 9** 绑定 D1 数据库
   - 如果创建了 `d1-manager-jacoblincool`，将其绑定为 `DB`
   - 如果有多个数据库，可以全部绑定（如 `DB_production`、`DB_dev` 等）
5. 在 **Deployments** 中重新部署

#### 使用 Wrangler 管理数据库（可选）

创建数据库后，您可以使用 Wrangler 进行一些基本操作：

```bash
# 查看数据库信息
wrangler d1 info d1-manager-jacoblincool

# 执行 SQL 命令（创建表等）
wrangler d1 execute d1-manager-jacoblincool --command "CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)"

# 从文件执行 SQL
wrangler d1 execute d1-manager-jacoblincool --file=./schema.sql

# 查看数据库中的表
wrangler d1 execute d1-manager-jacoblincool --command "SELECT name FROM sqlite_master WHERE type='table'"
```

> **提示**：虽然可以用 Wrangler 管理数据库，但部署 D1 Manager 后，使用 Web UI 会更加方便。

### 步骤 8：查看部署日志（可选）

```bash
# 查看实时部署日志
pnpm tail

# 或者手动使用 wrangler 命令
wrangler pages deployment tail --project-name d1-manager-JacobLinCool
```

---

## 部署后配置

### 1. 初始化数据库（如果创建了新数据库）

如果您在步骤 3 中创建了新的测试数据库 `d1-manager-jacoblincool`，数据库目前是空的，需要创建一些表和数据来测试功能。

#### 方法一：通过 D1 Manager Web UI（推荐）

1. 访问您的 D1 Manager 网站：`https://d1-manager-jacoblincool.pages.dev`
2. 在左侧数据库列表中选择 `default`（对应 `d1-manager-jacoblincool` 数据库）
3. 点击 **Run Query** 或 **查询** 标签
4. 在查询编辑器中输入以下 SQL：

```sql
-- 创建用户表
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 创建文章表
CREATE TABLE posts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  content TEXT,
  user_id INTEGER,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- 插入测试用户数据
INSERT INTO users (name, email) VALUES
  ('张三', 'zhangsan@example.com'),
  ('李四', 'lisi@example.com'),
  ('王五', 'wangwu@example.com');

-- 插入测试文章数据
INSERT INTO posts (title, content, user_id) VALUES
  ('第一篇文章', '这是张三的第一篇文章内容', 1),
  ('技术分享', '关于 Cloudflare D1 的使用心得', 2),
  ('学习笔记', '今天学习了 SvelteKit', 1);
```

5. 点击 **Execute** 或 **执行** 按钮
6. 查看执行结果，确认表和数据已创建成功
7. 点击左侧的 **Tables** 或 **数据表** 标签，您应该能看到 `users` 和 `posts` 两个表

#### 方法二：通过 Wrangler CLI

如果您使用命令行部署，也可以通过 Wrangler 初始化数据库：

```bash
# 创建 schema.sql 文件
cat > schema.sql << 'EOF'
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE posts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  content TEXT,
  user_id INTEGER,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

INSERT INTO users (name, email) VALUES
  ('张三', 'zhangsan@example.com'),
  ('李四', 'lisi@example.com'),
  ('王五', 'wangwu@example.com');

INSERT INTO posts (title, content, user_id) VALUES
  ('第一篇文章', '这是张三的第一篇文章内容', 1),
  ('技术分享', '关于 Cloudflare D1 的使用心得', 2),
  ('学习笔记', '今天学习了 SvelteKit', 1);
EOF

# 执行 SQL 文件
wrangler d1 execute d1-manager-jacoblincool --file=./schema.sql
```

#### 如果您绑定的是已有数据库

如果您在步骤 3 中选择绑定已有的数据库，那么您的数据已经存在，可以直接在 D1 Manager 中查看和管理：

1. 访问 D1 Manager 网站
2. 选择对应的数据库
3. 浏览现有的表和数据
4. 使用 SQL 查询功能进行各种操作

### 2. 配置语义查询（可选）

如果您想使用**自然语言查询**功能：

1. 进入项目的 **Settings > Environment variables**
2. 添加环境变量：
   - **Production** 环境
     - `OPENAI_API_KEY`：您的 OpenAI API 密钥
     - `OPENAI_MODEL`：`gpt-4o-mini` 或其他模型
3. 重新部署项目

> **提示**：语义查询功能可以将自然语言转换为 SQL 查询，例如"显示所有用户"会被转换为 `SELECT * FROM users`。

### 3. 绑定 Cloudflare AI（可选）

如果您想使用 Cloudflare AI 而不是 OpenAI：

1. 在项目的 **Settings > Functions > AI Bindings** 中
2. 添加绑定：
   - **Variable name**：`AI`
   - 保存后重新部署
3. 可选添加环境变量：
   - `CFAI_MODEL`：默认为 `@cf/mistral/mistral-7b-instruct-v0.1`

---

## 常见问题与故障排除

### 1. 构建失败

**问题**：部署时构建失败
**解决方案**：
- 检查 Node.js 版本（建议 v18+）
- 确保 `package.json` 中的依赖正确
- 查看构建日志中的错误信息
- 尝试本地运行 `pnpm build` 测试

### 2. 页面显示空白或错误

**问题**：访问网站时页面空白或显示错误
**解决方案**：
- 检查是否已绑定 D1 数据库
- 确保数据库绑定的变量名以 `DB` 开头
- 检查浏览器控制台的错误信息
- 重新部署项目

### 3. 无法访问数据库

**问题**：UI 中看不到数据库或提示数据库错误
**解决方案**：
- 确认 D1 数据库已正确绑定
- 检查变量名是否正确（`DB`、`DB_test` 等）
- 在 Dashboard 中验证数据库是否存在
- 绑定后需要重新部署

### 4. 语义查询不工作

**问题**：自然语言查询功能无法使用
**解决方案**：
- 确认已添加 `OPENAI_API_KEY` 环境变量
- 检查 API 密钥是否有效
- 验证 OpenAI 账户是否有足够的额度
- 查看网络请求是否成功（浏览器开发者工具）

### 5. 部署后修改未生效

**问题**：修改代码或配置后部署未生效
**解决方案**：
- 清除浏览器缓存
- 在 Deployments 中确认是否部署成功
- 检查是否部署到了正确的环境（Production/Preview）
- 等待几分钟让 CDN 缓存更新

### 6. Cloudflare Access 配置问题

#### 问题 6.1：生产环境需要验证，但预览环境不需要

**问题描述**：
- 访问 `https://d1-manager-jacoblincool.pages.dev` 需要邮箱验证
- 但访问 `https://9fd3a590.d1-manager-jacoblincool.pages.dev` 不需要验证

**原因**：
只配置了保护生产环境的域名，没有保护预览环境的子域名。预览环境的 URL 使用随机前缀（如 `9fd3a590`），每次部署都会变化。

**解决方案**：
1. 进入 **Zero Trust > Access > Applications**
2. 找到您的 `D1 Manager` 应用
3. 点击 **Edit** 编辑应用
4. 在 **Application domain** 部分：
   - 删除现有的域名配置
   - 添加新的域名配置：
     - **Subdomain**: `*`（通配符）
     - **Domain**: `d1-manager-jacoblincool.pages.dev`
5. 保存配置
6. **清除浏览器缓存和 Cookie**
7. 重新测试两个 URL，现在都应该需要验证

**验证步骤**：
```bash
# 打开隐私/无痕浏览窗口
# 访问生产环境
https://d1-manager-jacoblincool.pages.dev
# 应该要求登录 ✅

# 访问预览环境
https://9fd3a590.d1-manager-jacoblincool.pages.dev
# 现在也应该要求登录 ✅
```

**配置示例**：
```
正确配置：
  Subdomain: *
  Domain: d1-manager-jacoblincool.pages.dev

错误配置：
  Subdomain: （空）
  Domain: d1-manager-jacoblincool.pages.dev
  # 这样只保护了根域名，不保护子域名
```

#### 问题 6.2：配置 Access 后完全无法访问

**问题**：配置 Cloudflare Access 后，任何人（包括自己）都无法访问

**原因**：
- 访问策略配置错误
- 邮箱地址输入错误
- 策略 Action 设置为 `Block` 而不是 `Allow`

**解决方案**：
1. 检查策略配置：
   - 进入 **Zero Trust > Access > Applications**
   - 编辑您的应用
   - 查看 **Policies** 标签
   - 确认有一个 **Action: Allow** 的策略
   - 确认 **Include** 规则中包含您的邮箱
2. 如果配置正确但仍无法访问：
   - 检查垃圾邮件文件夹中的验证码邮件
   - 尝试使用其他邮箱地址
   - 联系 Cloudflare 支持

#### 问题 6.3：每次访问都要验证码，很麻烦

**问题**：每次打开网站都需要输入验证码

**解决方案**：
1. 调整会话持续时间：
   - 编辑 Access 应用
   - 将 **Session duration** 设置为 `24 hours` 或更长
   - 最长可设置为 `720 hours`（30 天）
2. 确保浏览器允许 Cookie：
   - Access 使用 Cookie 保持会话
   - 检查浏览器是否阻止了第三方 Cookie
3. 不要使用隐私/无痕模式：
   - 隐私模式会清除 Cookie，导致需要重新验证

#### 问题 6.4：团队成员无法访问

**问题**：添加了团队成员的邮箱，但他们仍然无法访问

**解决方案**：
1. 检查邮箱地址是否正确：
   - 进入 Access 应用的 Policies
   - 确认邮箱地址拼写正确
2. 确保策略是 **Allow** 而不是 **Block**
3. 让团队成员：
   - 清除浏览器缓存和 Cookie
   - 检查垃圾邮件文件夹
   - 使用正确的邮箱地址登录
4. 考虑使用 **Group** 功能：
   - 在 Zero Trust 中创建一个 Group
   - 将所有团队成员添加到 Group
   - 在 Access 策略中引用这个 Group

#### 问题 6.5：如何查看谁访问了我的 D1 Manager？

**解决方案**：
1. 进入 **Zero Trust > Logs > Access**
2. 可以看到所有访问请求的日志：
   - 访问时间
   - 用户邮箱
   - 访问的 URL
   - 是否允许访问
3. 使用过滤器筛选特定应用或用户的日志
4. 可以导出日志进行分析

> **重要提示**：
> - 使用通配符 `*` 是保护所有子域名（包括预览环境）的最佳方式
> - 定期检查 Access 日志，发现异常访问
> - 为不同环境（生产、测试）考虑使用不同的 Access 策略

---

## 更新和维护

### 更新项目代码

**方式一：通过 GitHub（自动部署）**
1. 在本地修改代码
2. 提交并推送到 GitHub
   ```bash
   git add .
   git commit -m "更新说明"
   git push origin main
   ```
3. Cloudflare Pages 会自动检测更新并重新部署

**方式二：通过 Wrangler CLI**
1. 本地修改代码
2. 运行构建和部署
   ```bash
   pnpm build
   pnpm upload
   ```

### 同步上游更新

如果原项目有更新，您想同步到您的 Fork：

```bash
# 添加上游仓库
git remote add upstream https://github.com/JacobLinCool/d1-manager.git

# 拉取上游更新
git fetch upstream

# 合并更新
git merge upstream/main

# 推送到您的仓库
git push origin main
```

---

## 项目架构说明

### 技术栈

- **前端框架**：SvelteKit 5.x
- **UI 组件**：DaisyUI 5.x（基于 Tailwind CSS 4.x）
- **部署平台**：Cloudflare Pages
- **数据库**：Cloudflare D1（SQLite）
- **国际化**：svelte-i18n（支持中文、英文、西班牙语、日语）
- **包管理器**：pnpm 10.x

### 目录结构

```
d1-manager/
├── src/
│   ├── routes/              # SvelteKit 路由
│   │   ├── +layout.svelte   # 全局布局
│   │   ├── +page.svelte     # 首页
│   │   ├── db/              # 数据库管理页面
│   │   └── api/             # API 路由
│   ├── lib/                 # 共享组件和工具
│   └── app.html             # HTML 模板
├── locales/                 # 国际化翻译文件
├── static/                  # 静态资源
├── .svelte-kit/             # SvelteKit 构建输出
│   └── cloudflare/          # Cloudflare Pages 部署文件
├── package.json             # 项目依赖
├── svelte.config.js         # SvelteKit 配置
└── README.md                # 项目说明
```

### 关键配置文件

- **svelte.config.js**：SvelteKit 配置，使用 `@sveltejs/adapter-cloudflare` 适配器
- **package.json**：定义了构建和部署脚本
  - `pnpm build`：构建项目
  - `pnpm upload`：构建并部署到 Cloudflare Pages
  - `pnpm tail`：查看部署日志

---

## 安全建议

1. **启用 Cloudflare Access**：保护您的管理界面，防止未授权访问
2. **限制 API 访问**：如果使用 API 功能，考虑添加身份验证
3. **环境变量保护**：不要在代码中硬编码敏感信息（如 API 密钥）
4. **定期更新**：保持项目依赖和 Cloudflare 服务的更新
5. **监控使用**：定期检查 D1 数据库和 Pages 的使用情况

---

## 相关资源

- **项目 GitHub**：https://github.com/JacobLinCool/d1-manager
- **Cloudflare Pages 文档**：https://developers.cloudflare.com/pages/
- **Cloudflare D1 文档**：https://developers.cloudflare.com/d1/
- **SvelteKit 文档**：https://kit.svelte.dev/
- **Wrangler CLI 文档**：https://developers.cloudflare.com/workers/wrangler/

---

## 总结

恭喜！您已经成功将 D1 Manager 部署到 Cloudflare。

### 部署完成清单

请确认以下所有步骤都已完成：

- ✅ **Cloudflare Pages 项目已创建**：项目名称为 `d1-manager-JacobLinCool`
- ✅ **D1 数据库已准备**：
  - 已创建新数据库 `d1-manager-jacoblincool`，或
  - 已确认要使用的现有数据库
- ✅ **数据库已绑定**：至少绑定了一个 D1 数据库到 Pages 项目
- ✅ **项目已部署成功**：可以访问 `https://d1-manager-jacoblincool.pages.dev`
- ✅ **数据库可见**：在 D1 Manager UI 中能看到绑定的数据库

### 您现在可以做什么

通过 D1 Manager，您现在可以：

- ✅ **查看数据库结构**：浏览所有表、字段、索引等信息
- ✅ **运行 SQL 查询**：执行任意 SQL 语句（SELECT、INSERT、UPDATE、DELETE 等）
- ✅ **使用语义查询**：用自然语言查询数据（如已配置 OpenAI API）
- ✅ **编辑表数据**：通过友好的 UI 界面添加、修改、删除记录
- ✅ **管理多个数据库**：在一个界面中切换管理多个 D1 数据库
- ✅ **导出数据**：将数据导出为 SQL 或其他格式
- ✅ **使用 API**：通过编程方式访问数据库（见 API 文档）

### 下一步建议

根据您的使用场景，建议进行以下配置：

#### 对于测试和学习用户

1. **创建测试数据**：使用本指南"部署后配置"部分的 SQL 示例创建表和数据
2. **探索功能**：尝试运行各种 SQL 查询，熟悉 D1 Manager 的各项功能
3. **测试语义查询**：配置 OpenAI API，体验自然语言查询功能

#### 对于生产环境用户

1. **配置访问控制**：使用 Cloudflare Access 保护您的管理界面（见步骤 12）
2. **绑定生产数据库**：将您的实际生产数据库绑定到 D1 Manager
3. **设置监控**：在 Cloudflare Dashboard 中设置使用量监控和告警
4. **定期备份**：使用 D1 Manager 的导出功能定期备份数据
5. **团队协作**：使用 Cloudflare Access 配置团队成员的访问权限

### 资源和支持

如果遇到任何问题或需要更多帮助：

- 📖 **本指南的"常见问题与故障排除"部分**：涵盖了大多数常见问题
- 🐛 **项目 Issues**：https://github.com/JacobLinCool/d1-manager/issues
- 📚 **Cloudflare D1 文档**：https://developers.cloudflare.com/d1/
- 📚 **Cloudflare Pages 文档**：https://developers.cloudflare.com/pages/
- 🔧 **SvelteKit 文档**：https://kit.svelte.dev/

### 重要提醒

1. **数据安全**：
   - 请务必配置访问控制，不要让数据库管理界面公开访问
   - 不要在生产数据库中执行未经测试的 SQL 语句
   - 定期备份重要数据

2. **使用限制**：
   - Cloudflare D1 有免费额度限制，请注意监控使用量
   - 超出免费额度可能产生费用

3. **最佳实践**：
   - 为不同环境（测试、开发、生产）使用不同的数据库绑定
   - 使用有意义的变量名（如 `DB_production`、`DB_test`）
   - 定期更新 D1 Manager 以获得最新功能和安全修复

---

## 附录：完整的操作步骤总结

### 最小化部署步骤（适用于初次使用）

如果您是第一次使用，只需完成以下核心步骤：

1. **Fork 项目**到您的 GitHub 账号
2. **登录 Cloudflare Dashboard**
3. **创建 D1 数据库** `d1-manager-jacoblincool`
4. **创建 Pages 项目**，连接 GitHub 仓库，项目名称 `d1-manager-JacobLinCool`
5. **配置构建**：框架选 SvelteKit，构建目录 `.svelte-kit/cloudflare`
6. **部署项目**
7. **绑定数据库**：在 Settings > Functions 中，将 `d1-manager-jacoblincool` 绑定为 `DB`
8. **重新部署**
9. **访问网站**并开始使用

### 完整功能配置步骤

如果您需要完整的功能配置：

- 完成上述所有步骤
- 配置 **Cloudflare Access** 保护访问
- 添加 **OpenAI API Key** 环境变量启用语义查询
- 绑定多个数据库以同时管理
- 配置 **Cloudflare AI** 作为语义查询的替代方案

---

祝您使用愉快！如果本指南对您有帮助，欢迎给项目点个 Star ⭐
