# Product Architecture Diagrams Skill

一个用于 Codex 的产品架构图生成 Skill。

它可以把产品描述、PRD、模块清单或截图风格要求，转成可直接用于汇报的分层产品架构图。默认产物不是普通 Mermaid，而是绚烂的 HTML/SVG 架构图，并支持保存为 PNG / JPG。

## 能力

- 自动判断图型：分层平台图、业务关系图、能力地图、AI 数据架构、C4 容器图。
- 内置产品架构图方法论：用户体验五层面、C4、业务/应用/数据/技术域、ArchiMate 分层、Capability Mapping。
- 默认生成上下分层、色块清晰、适合 PPT/文档的 HTML 架构图。
- HTML 产物内置 `保存为 PNG` 和 `保存为 JPG`。
- 支持在用户明确要求时生成 imagegen / Image 2 绘图提示词。

## 安装

```bash
cp -R . ~/.codex/skills/product-architecture-diagrams
```

或者只复制核心目录：

```bash
mkdir -p ~/.codex/skills/product-architecture-diagrams
cp -R SKILL.md agents references ~/.codex/skills/product-architecture-diagrams/
```

## 使用

```prompt
用 $product-architecture-diagrams 帮我画一个智能风控产品架构图，包含用户端、运营端、风控评分、报告生成、模型训练、标签系统、数据仓库、监控运维。
```

## 示例

示例文件在 `examples/`：

- `product-architecture-diagrams-demo.html`
- `product-architecture-diagrams-demo-layered.png`
- `product-architecture-diagrams-demo-ai.png`

## 目录

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── diagram-types.md
│   ├── html-export.md
│   ├── methodology.md
│   └── templates.md
└── examples/
    ├── product-architecture-diagrams-demo.html
    ├── product-architecture-diagrams-demo-layered.png
    └── product-architecture-diagrams-demo-ai.png
```
