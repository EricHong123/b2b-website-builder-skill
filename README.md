# B2B 独立站建站与交付 Skill

把企业介绍、产品表、图片和旧网址交给 AI，从资料整理开始，做出能在本地预览的网站。项目需要 WordPress 时，由 WordPress 管内容，Agent 负责起草、翻译和提交；没有 CMS 的新项目也可以选 Agent 原生内容方案。两条路线都支持规划成单 VPS 交付。

**第一次用**，先打开[客户建站资料表](skills/b2b-website-delivery/assets/project-input/客户建站资料表.md)。已有产品目录、公司介绍或规格书可以直接交给 AI，只补缺少的信息。填写后的资料请放在客户自己的项目目录。

| 要做什么 | 打开哪个文件 |
| --- | --- |
| 安装后让 AI 开始建站 | [Skill 入口](skills/b2b-website-delivery/SKILL.md) · [可直接复制的提示词](skills/b2b-website-delivery/references/prompts.md) |
| 整理产品、图片、文章、已收录网址和接入需求 | [可复制的客户资料包](skills/b2b-website-delivery/assets/project-input/) |
| 用同一套流程为下一个客户做不同设计 | [页面、内容与本地预览](skills/b2b-website-delivery/references/site-build.md) |
| 了解真实案例，或画新客户的单 VPS 方案 | [三种架构的适用条件和单 VPS 示意图](skills/b2b-website-delivery/references/architecture.md) |
| 接 WordPress 和 Agent，规划多语种文章 URL | [内容接入及发布](skills/b2b-website-delivery/references/publishing.md) |
| 检查 SEO、AI 搜索（GEO）、表单和上线配置 | [上线前技术检查](skills/b2b-website-delivery/references/launch.md) |
| 给客户看架构和上线前要检查的 16 项内容 | [下载 Word 文档](skills/b2b-website-delivery/assets/client-kit/网站架构与上线检查表.docx?raw=1) · [单 VPS 图 PNG](skills/b2b-website-delivery/assets/client-kit/wordpress-single-vps.png) · [可编辑 SVG](skills/b2b-website-delivery/assets/client-kit/wordpress-single-vps.svg) |

Word 第一页内嵌网站、WordPress 与 Agent 同机的目标架构图，第二页是 16 项上线前检查。迁站对照时可另外查看[脱敏历史案例图](skills/b2b-website-delivery/assets/client-kit/wordpress-reference.png)。

## 在 Codex 中使用

如果已有 Skill 安装器，把这句话发给 Codex：

```text
请从 GitHub 仓库 EricHong123/b2b-website-delivery-skill 安装 skills/b2b-website-delivery。
```

也可以在 macOS 或 Linux 上首次手动安装：

```bash
git clone https://github.com/EricHong123/b2b-website-delivery-skill.git
mkdir -p ~/.codex/skills
ln -s "$PWD/b2b-website-delivery-skill/skills/b2b-website-delivery" ~/.codex/skills/b2b-website-delivery
```

保留克隆目录，重新打开 Codex 后输入：

```text
使用 $b2b-website-delivery，根据我提供的企业资料做一个英语和西班牙语的 B2B 询盘站。
网站、WordPress 和 Agent 计划放在同一台 VPS。先交付本地预览、多语种 URL 表和待补资料清单。
```

其他支持本地指令的 AI 工具也能读取整个 Skill 文件夹。对于只接受对话输入的工具，上传所需参考文件并使用[建站提示词](skills/b2b-website-delivery/references/prompts.md)。

## 开源范围

本仓库按 [MIT 许可证](LICENSE) 发布原创交付说明、空白模板、示例和脱敏图文。运行网站所需的 Agent、WordPress 扩展、构建器和托管环境由项目另行提供或实现。克隆本仓库即可使用资料包；接入真实服务后，再按项目实际环境验证发布和询盘。
