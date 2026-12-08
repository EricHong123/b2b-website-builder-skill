# 架构怎么选

| 项目条件 | 内容由谁保存 | 公开站点与发布 |
| --- | --- | --- |
| 脱敏历史案例 | Headless WordPress 保存文章、产品字段与媒体，Vue 控制台和 FastAPI Agent 协助运营 | VPS 准备内容快照并构建 Next.js 静态页面，经校验后用 rsync 同步至 Apache 静态托管，第三方表单通知收件人 |
| 客户要求网站、WP、Agent 在同一台 VPS | WordPress 是内容主库，Agent 通过已验证的 Connector 读写，MariaDB 及上传目录持久化 | 同机边缘代理分发站点、CMS、Agent 三个域名。构建服务写候选版本，校验后切换静态目录。询盘入口和邮件另测 |
| 新项目选择 Agent 原生内容平台 | Agent 管理产品、文章、语言版本和修订；参考设计使用 SQLite 持久卷 | 同机前台与 Agent 后台两个域名；内容适配器向静态构建器供稿。原生询盘持久化、媒体、增量发布要在实际组件验证 |

历史案例依据前端依赖清单、静态导出配置、语言路由、文章构建脚本、联络表单及既有发布说明整理。案例使用 Next.js 14、React 18、TypeScript、Tailwind CSS 3。这里只将版本用于识别案例。新项目按自己的兼容清单锁定受维护的框架、Node、依赖和构建环境。开源包提供工作流程和输入模板，没有生产镜像。案例架构图可下载为 [PNG](../assets/client-kit/wordpress-reference.png) 或 [SVG](../assets/client-kit/wordpress-reference.svg)。

## 单 VPS 的 WordPress 目标图

```mermaid
flowchart TB
  Person["访客与搜索引擎"]
  Editor["内容运营人员"]
  subgraph VPS["单个客户的一台 VPS"]
    Edge["HTTPS 边缘代理"]
    Web["公开静态站点 · 当前版本"]
    WP["Headless WordPress + Connector"]
    Agent["Agent 后台"]
    Work["发布队列与构建器"]
    Check["候选静态页面 · SEO 与语言校验"]
    DB[("内容数据库与媒体")]
    Lead["询盘接收与通知队列"]
    Store[("持久化询盘")]
    Edge -->|"公开域名"| Web
    Edge -->|"CMS 域名 · 鉴权写入"| WP
    Edge -->|"Agent 域名 · 员工登录"| Agent
    Agent -->|"经授权起草和提交"| WP
    WP --> DB
    WP -->|"内容变更事件"| Work
    Work -->|"读取固定快照并导出"| Check
    Check -->|"校验通过后切换"| Web
    Edge -->|"站点同源询盘入口"| Lead
    Lead --> Store
  end
  Person --> Edge
  Editor --> Edge
  Lead -->|"已存储后异步通知"| Mail["邮件服务"]
```

为客户演示或插入 Word 时，可直接使用[单 VPS 图片](../assets/client-kit/wordpress-single-vps.png)和[可编辑矢量图](../assets/client-kit/wordpress-single-vps.svg)。这张图是新项目的部署设计。选择哪种代理、Connector、队列和表单处理器，要根据实际可用组件填写。[项目设置示例](../assets/project-input/site.example.json)采用 WP 三域名；原生项目把内容管理方改为 `agent`，移除 CMS 域名。数据库、文章快照、媒体和询盘分别确认写入方与备份方式。向量检索只在已启用的 Agent 功能需要时配置。

## 换一家客户时改哪里

- **客户设置**收纳域名、品牌、语言、每类内容的路径、产品字段与单位、表单接收角色、统计事件和 SEO 默认值。凭据由运行环境注入。
- **客户 UI**收纳导航、页面组合、字体、颜色、图片、产品卡与详情模块。适配器将内容转成稳定的展示字段，页面无需知道内容存在哪个系统。
- **发布配置**锁定前台、构建器、Agent 和适用的 Connector 版本。每客户单独的持久卷、任务和备份位置。用另一个虚构品牌在空目录生成预览，检查首页、元标签、询盘目的地和图片都随配置更换。
