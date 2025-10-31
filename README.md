# Trae MCP 工作区

该仓库用于集中管理 Trae AI 使用的 MCP 工具与文档。

## 目录结构
- `Sequential Thinking/`：顺序思考工具目录（待标准化命名）。
- `trae-openspec-mcp/`：OpenSpec 工具目录，含输出与示例代码。
- `文件夹说明.md`：统一的工具安装与使用说明。

## 快速开始（trae-openspec-mcp）
- 启动服务器：`npx -y trae-openspec-mcp`
- 在 Trae 中配置（片段）：
  ```json
  {
    "mcpServers": {
      "trae-openspec-mcp": {
        "command": "npx",
        "args": ["-y", "trae-openspec-mcp"]
      }
    }
  }
  ```
- 可用工具：`create_openspec_project`、`generate_openspec_spec`、`optimize_code_by_spec`

## 使用流程
1. 在本地启动 MCP 服务器。
2. 在 Trae 中连接到服务器并调用工具。
3. 将生成的规范与示例输出存放在 `trae-openspec-mcp/output/`。

## 可视化
```mermaid
flowchart TD
  A[本地 MCP 服务器] -->|npx -y trae-openspec-mcp| B[Trae 客户端]
  B --> C{调用工具}
  C --> C1[create_openspec_project]
  C --> C2[generate_openspec_spec]
  C --> C3[optimize_code_by_spec]
  C2 --> D[输出: output/]
  C3 --> D
```

## 注意事项
- Git 代理：当前全局代理为 `http://127.0.0.1:7890`。
- 提交信息：首次提交者设置为 `leon30083 <leon30083@users.noreply.github.com>`。
- 若需 CI/Release，可后续添加（当前用户反馈不需要）。