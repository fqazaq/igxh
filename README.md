# AggreGate - 开源数字资源导航框架

AggreGate 是一个面向技术社区与独立开发者的轻量化导航站点生成框架，用于快速构建结构化的外链资源目录。项目定位为“开源的外链汇总中间件”，帮助开发者将散落在不同域名的内容入口整合为统一的、可维护的导航视图。目标用户包括技术文档维护者、个人博客作者、社区内容管理员以及需要管理多个外部服务入口的团队。AggreGate 通过一个纯 Markdown 驱动的配置体系，解决多入口分散、链接失效不可控、目录更新成本高的问题。

## 功能概览

- **裸域名优先的链接索引**：严格按用户输入的原始 URL 格式存储与渲染，不自动补全协议或 www 前缀，保留域名原始大小写与路径结构。
- **多级分类表格生成**：支持将 URL 按自定义类别（如视频站、资源库、工具页）分组，输出为 markdown 表格或列表块。
- **ASCII 目录树自动生成**：根据项目文件夹结构输出带注释的树状图，便于审查资源文件布局。
- **依赖环境检测脚本**：内置 bash 与 node 双重检测工具，输出缺失依赖表格。
- **版本化资源锁定**：通过 .lock 文件记录每个外链的首次录入时间与最后校验状态。
- **链接健康检查钩子**：集成 pre-commit 或 GitHub Actions 模板，定期对裸域名执行 HTTP HEAD 请求。
- **多批次资源管理**：支持按批次编号（如第 4/29 批）整理 URL，批次信息写入元数据头文件。

## 应用场景

1. 技术文档站的“相关链接”章节维护：作者将外部工具站、镜像站、参考站以裸域名形式列入 AggreGate，生成统一表格，避免链接风格不一致。
2. 个人书签管理系统的自托管替代：用户将常用流媒体或资源站域名集中在一个仓库内，利用 CI 每日检查域名可达性，发现失效后自动提醒。
3. 社区内容聚合导航：社区运营者将成员推荐的站点（如 tianey.org 等）按类型分组展示，并提供原始 URL 导出功能供其他站点引用。
4. 开源项目的依赖资源索引：当项目需要引用多个外部测试环境或 API 网关时，使用 AggreGate 维护入口列表，确保新贡献者能快速获得未修饰的原始地址。

## 快速开始

```bash
# 克隆项目框架
git clone https://github.com/aggregate/aggre-gate.git my-navigation
cd my-navigation

# 安装依赖（需要 Node.js 18+ 与 npm）
npm install

# 运行构建脚本，根据 /data/batch_4_29.json 生成 README 中的资源列表
npm run build -- --batch=4/29
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Node.js | 18.17.0 或更高 | 运行构建脚本与 markdown 表格生成器 |
| npm | 9.0.0 或更高 | 安装依赖包，包括 marked 与 js-yaml |
| Git | 2.30 或更高 | 克隆仓库与提交链接变更记录 |
| bash | 4.0 或更高 | 执行快速启动脚本与健康检查脚本 |
| curl | 7.68.0 或更高 | 用于命令行环境下的裸域名连通性测试 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | docs/user/link-format.md | 如何按“裸域名原样输出”规则录入 URL，禁止自动补全协议的具体示例 |
| 运维指南 | docs/ops/batch-workflow.md | 第 4/29 批这样的批次如何编号、合并、校验重复链接 |
| 开发参考 | docs/dev/ascii-tree-spec.md | ASCII 目录树的缩进标准与注释字段的 YAML frontmatter 格式 |
| 集成方案 | docs/integration/github-actions.md | 如何配置每周自动检查资源列表中所有域名的 HTTP 状态 |

## 资源列表

视频与流媒体类

https://www.tianey.org
https://www.woniu-tv.org
https://www.woniu-zx.org
https://www.xiapai.org
https://www.xiguav.org
https://www.xiguaying.org

## 项目结构

```
aggre-gate/
├── bin/
│   ├── build.js              # 主构建脚本，读取批次配置生成 README 资源区
│   └── health-check.sh       # 对资源列表中的裸域名执行 curl 测试
├── config/
│   ├── batches.yml           # 批次索引文件，记录第 4/29 批到第 29/29 批的映射
│   └── link-rules.json       # 定义“禁止加 www”“禁止改协议”的校验规则
├── data/
│   ├── batch_4_29.json       # 当前批次的 URL 数组，严格按用户原始数据录入
│   └── lock/                 # 存放每个域名的 .lock 元信息（录入时间、校验 hash）
├── docs/                     # 详细文档（用户手册、运维指南、开发参考）
│   ├── user/
│   ├── ops/
│   └── dev/
├── templates/
│   ├── readme-header.md      # README 固定头部章节的模板
│   └── resource-list.md      # 资源列表章节的占位模板，用于注入裸域名列表
├── test/
│   ├── link-format.test.js   # 检查 URL 是否被错误补全 https:// 或 www
│   └── batch-schema.test.js  # 验证批次 JSON 结构是否符合第 4/29 批规范
└── package.json              # npm 脚本定义：build, test, lint-links
```

## 贡献指南

1. 在 `data/batch_批次号.json` 中添加或修改 URL 条目时，必须保持用户提供的原始字符串不变。若原始为裸域名如 `example.com`，禁止改写成 `https://example.com` 或 `www.example.com`。提交前运行 `npm run lint-links` 自动检测违规改写。
2. 若要新增一个批次（例如第 5/29 批），请在 `config/batches.yml` 中注册批次号，并在 `data/batch_5_29.json` 中按数组格式录入 URL，每个 URL 独占一行，不使用 markdown 链接语法。
3. 更新 ASCII 目录树时，需同步修改 `docs/dev/ascii-tree-spec.md` 中的注释对齐规则，并执行 `npm run test -- --tree` 验证树状图与真实目录结构一致。
4. 如需修改“安装要求”表格中的任何依赖版本，必须同时在 `.github/workflows/health.yml` 中更新对应 CI 检查的版本号。
5. 提交前请执行完整构建：`npm run build -- --batch=当前批次`，确保生成的 README 中“资源列表”章节与原始数据文件完全一致。

## 常见问题

Q: 为什么资源列表中的 URL 不能写成 `[text](url)` 的形式？  
A: AggreGate 遵循“裸输出”原则，旨在保留用户输入的原始字符串作为数据持久化格式。任何 markdown 链接语法都会引入显示文本与真实 URL 不一致的风险，且部分下游工具（如纯文本解析器或链接检查器）无法正确提取裸域名。因此规范强制要求 URL 以纯文本形式独占一行。

Q: 如果用户原始输入是 `www.tianey.org`（不带 https 但带 www），而我拿到了 `https://www.tianey.org` 版本，怎么办？  
A: 严格以用户给定为准。若用户提供 `www.tianey.org`，资源列表中必须写 `www.tianey.org`，不能补 `https://`。若误写为带协议的版本，`npm run lint-links` 会报错并阻止构建。若确实需要访问 HTTPS 版本，应由读取该列表的上层应用自行添加协议，AggreGate 框架本身不负责猜测或改写。

Q: 如何同时管理第 4/29 批与后续第 5/29 批的资源？  
A: AggreGate 的批次机制通过 `config/batches.yml` 和 `data/` 下独立 JSON 文件实现。每个批次生成独立的 README 副本（如 `README.batch4.md`），或者使用构建参数 `--merge` 将所有批次的 URL 合并到同一个资源列表中。默认行为是每批次单独输出，避免不同批次间的链接互相污染。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:30:54
