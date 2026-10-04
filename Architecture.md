# Architecture

![Package architecture](images/architecture.png)

| Package | Role |
|---|---|
| [`@vrillabs/mdui-core`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/core) | Parser, AST, diagnostics, attribute/frontmatter parsing, shared link-scheme policy |
| [`@vrillabs/mdui-spec`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/spec) | JSON Schema for the AST, conformance corpus and runners |
| [`@vrillabs/mdui-catalog`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/catalog) | Component catalogs and design-system tokens |
| [`@vrillabs/mdui-lint`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/lint) | Rules E/W/I with fixes and a SARIF/JSON reporter |
| [`@vrillabs/mdui-render`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/render) | Accessible HTML renderer |
| [`@vrillabs/mdui-tools`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/tools) | Include/data resolution, state expansion, helpers shared by CLI and MCP |
| [`@vrillabs/mdui-tokens`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/tokens) | Design-token resolution |
| [`@vrillabs/mdui-grammar`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/grammar) | TextMate/Tree-sitter grammar and parity checker |
| [`@vrillabs/mdui-sync`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/sync) | Spec-driven-development round-tripping (`--confirm` required to write) |
| [`@vrillabs/mdui-oracle`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/oracle) | Browser-based checks against rendered output |
| [`@vrillabs/mdui-export`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/export) | A2UI v1.0 and json-render exporters with explicit warnings |
| [`@vrillabs/mdui-embed`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/embed) | Self-contained SVG renderer, `mdui` fences, markdown-it/remark/rehype adapters |
| [`@vrillabs/mdui-mcp`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/mcp) | Model Context Protocol server (`mdui-mcp`, 14 tools) |
| [`@vrillabs/mdui-cli`](https://github.com/dubzrn/markdown-ui-dsl/tree/main/packages/cli) | `mdui` command line |
