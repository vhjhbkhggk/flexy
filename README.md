# Jiebao Resource Hub

Jiebao Resource Hub is a curated technical documentation and external reference aggregation platform designed for developers, data analysts, and system administrators who need rapid access to specialized domain-specific resources. The project addresses the common pain point of fragmented bookmarks and inconsistent documentation sources by providing a structured, version-controlled repository of verified external links, API references, and community-driven toolchains.

Target users include backend engineers working with distributed systems, frontend developers requiring up-to-date CDN and build tool documentation, and DevOps practitioners managing multi-environment deployments. The project does not host any third-party content but serves as a reliable index with availability checking, categorical tagging, and historical change tracking for each referenced resource. All entries are manually reviewed and updated on a weekly cycle to ensure relevance and accessibility.

## 功能概览

**结构化资源索引** - Organizes external URLs into logical categories such as official portals, competition leaderboards, and real-time data dashboards, with each entry including a brief functional description and last-verified timestamp.

**自动化可用性检测** - Periodically pings each registered endpoint to detect HTTP status changes, DNS resolution failures, or SSL certificate expirations, flagging degraded resources for manual review.

**版本化变更日志** - Maintains a Git-based history of all additions, removals, and URL updates, allowing users to audit when a specific resource was introduced or modified.

**标签与全文搜索** - Supports free-text search across resource titles, descriptions, and custom tags, with fuzzy matching for typo-tolerant discovery of related links.

**Markdown 原生渲染** - Displays all documentation and resource lists as pure Markdown, ensuring compatibility with GitHub, GitLab, and any standard Markdown viewer without additional dependencies.

**离线缓存模式** - Generates a static JSON snapshot of the entire resource index during each build, enabling local browsing and quick lookups even when the primary repository is unreachable.

**自定义分类插件** - Allows users to define additional taxonomy schemas via YAML configuration, enabling team-specific groupings without forking the core index.

**单命令同步更新** - Provides a CLI tool that fetches the latest resource metadata from the upstream repository and merges local overrides with conflict resolution prompts.

## 应用场景

**内部开发团队文档门户** - A microservices team can use Jiebao Resource Hub as their single source of truth for linking to internal Swagger UI endpoints, staging environment dashboards, and shared Kafka monitoring tools. The structured index replaces scattered wiki pages and reduces onboarding time for new engineers.

**开源项目外链维护** - Maintainers of a popular data pipeline framework can embed Jiebao Resource Hub in their README to point users to official benchmark sites, community-run leaderboards, and third-party analytics platforms. The automated availability checks alert maintainers when a referenced external tool changes its domain or goes offline.

**个人知识管理工作流** - A freelance data consultant can customize the resource categories to track client-specific reporting portals, cloud provider status pages, and regulatory documentation sources. The versioned change log provides an audit trail of which resources were used for each project deliverable.

**离线环境文档镜像** - Organizations operating in air-gapped networks can run the local cache mode to generate a static HTML export of all resource descriptions and metadata, then serve it via an internal static file server without requiring outbound internet access from production nodes.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/example/jiebao-resource-hub.git
cd jiebao-resource-hub

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Run the initial index build and validation
python build_index.py --verify --output dist/
```

After a successful build, open `dist/index.html` in your browser or serve the directory with any static HTTP server. To update the resource metadata, run `python sync.py --pull` and commit the resulting changes to your local branch.

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|----------|----------|------|
| Python | 3.9 或更高 | 核心索引构建与验证脚本运行环境 |
| Git | 2.25 或更高 | 用于克隆仓库及管理版本化变更日志 |
| pip | 21.0 或更高 | Python 包依赖安装工具 |
| requests | 2.28.0 | 用于外部端点的 HTTP 可用性检测 |
| PyYAML | 6.0 | 解析自定义分类配置文件 |
| Markdown | 3.4.0 | 将资源描述渲染为 HTML 静态页面 |
| pytest | 7.2.0 | 运行单元测试与集成测试套件（开发依赖） |
| black | 22.0.0 | 代码格式化工具（开发依赖） |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 入门指南 | `docs/getting-started.md` | 如何从零开始构建第一个资源索引，以及如何理解核心目录结构 |
| 分类架构 | `docs/taxonomy.md` | 自定义分类规则的设计原则，以及如何添加新的顶级类别 |
| CLI 参考 | `docs/cli-commands.md` | 所有可用命令行参数的详细说明，包括验证、同步和导出选项 |
| API 集成 | `docs/api-integration.md` | 如何编写插件以从外部 API 自动拉取资源元数据 |
| 贡献规范 | `CONTRIBUTING.md` | 提交新资源链接或更新现有条目时需要遵循的格式与流程 |
| 故障排查 | `docs/troubleshooting.md` | 常见构建错误、网络超时问题和本地缓存不一致的解决方案 |

## 资源列表

官方门户类

www.jiebaobifenwang.asia

www.puchaoguanwang.asia

联赛与竞赛平台类

www.jliansai.asia

www.puchaoliansai.asia

积分与排行榜系统类

www.nuochaojifenbang.asia

www.nuochaozuixinjifenbang.asia

## 项目结构

```
jiebao-resource-hub/
├── build_index.py          # 主入口脚本，触发完整构建流程
├── sync.py                 # 与上游仓库同步并合并本地覆盖
├── requirements.txt        # Python 运行时依赖列表
├── pyproject.toml          # 项目元数据与 black/isort 配置
├── .github/
│   └── workflows/
│       └── verify.yml      # GitHub Actions 定时验证所有外部链接
├── src/
│   ├── core/
│   │   ├── indexer.py      # 资源索引构建核心逻辑
│   │   ├── validator.py    # URL 可用性检测与状态缓存
│   │   └── cache.py        # 本地 JSON 快照读写接口
│   ├── cli/
│   │   ├── commands.py     # 命令行参数解析与路由
│   │   └── output.py       # 终端彩色日志与进度显示
│   └── plugins/
│       ├── taxonomy.py     # YAML 分类配置加载器
│       └── hooks.py        # 自定义构建前/后钩子函数
├── data/
│   ├── resources.yaml      # 主资源列表（标题、URL、描述、标签）
│   ├── taxonomy.yaml       # 分类层级与默认分组映射
│   └── overrides/          # 用户自定义覆盖文件（不提交至上游）
├── docs/
│   ├── getting-started.md
│   ├── taxonomy.md
│   ├── cli-commands.md
│   ├── api-integration.md
│   └── troubleshooting.md
├── tests/
│   ├── unit/
│   │   ├── test_indexer.py
│   │   └── test_validator.py
│   └── integration/
│       └── test_build.py
└── dist/                   # 构建输出目录（静态 HTML 与 JSON 快照）
    ├── index.html
    └── snapshot.json
```

## 贡献指南

1.  Fork 本仓库并在您的本地环境中完成克隆，然后创建一个以 `feat/` 或 `fix/` 为前缀的功能分支，确保分支名称简洁描述变更内容。

2.  编辑 `data/resources.yaml` 文件以添加新资源或修改现有条目，每个条目必须包含 `title`、`url`、`description` 和至少一个 `tags` 字段，并按照字母顺序对同一分类下的条目进行排序。

3.  在提交前运行 `python build_index.py --verify --strict` 以执行所有验证检查，包括 URL 可达性、YAML 语法正确性和标签一致性，确保没有任何警告或错误。

4.  为您的变更编写清晰的提交信息，使用约定式提交格式（如 `feat: add new portal entry` 或 `fix: update competition domain`），并在提交正文中说明变更理由和测试结果。

5.  向主仓库的 `develop` 分支发起拉取请求，等待至少一位维护者进行代码审查。审查通过后，您的变更将被合并并自动触发文档站点的重新部署。

## 常见问题

**问：如果某个外部资源链接失效，项目会如何处理？**

答：GitHub Actions 定时任务会每天执行一次可用性检测，并将失效链接记录到 `reports/broken-links.log` 文件中。同时，该资源条目会在生成的静态页面中被标记为“待验证”状态，但不会自动删除，以便维护者评估是更新 URL 还是彻底移除该条目。用户可以通过运行 `python sync.py --report` 手动生成当前所有链接的状态报告。

**问：能否在完全离线的环境中使用这个资源索引？**

答：可以。您只需在有网络的环境下执行一次完整构建，生成 `dist/` 目录下的静态文件和 `dist/snapshot.json` 快照，然后将整个 `dist/` 文件夹传输到离线环境中的任意 HTTP 服务器（如 Nginx 或 Python 的 `http.server`）即可正常浏览所有资源描述和元数据。但请注意，离线环境下无法进行实时可用性检测，所有链接状态将显示为构建时的缓存值。

**问：如何自定义分类结构，而不影响上游仓库的默认分类？**

答：在 `data/overrides/` 目录下创建一个 `custom-taxonomy.yaml` 文件，其中定义您自己的分类层级和资源分组规则。系统会优先读取该文件的内容，并将其与默认的 `data/taxonomy.yaml` 进行深度合并，仅覆盖您指定的部分，其他未修改的分类保持原样。该自定义文件不会被提交到上游，因此不会影响其他贡献者的工作流。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-06-24 01:15:42
