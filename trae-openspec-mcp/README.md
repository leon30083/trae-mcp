# trae-openspec-mcp

该目录用于安装与记录 Trae 使用的 MCP 工具 `trae-openspec-mcp` 的本地说明与测试文件。

## 安装与启动（方法2：全局安装）

```bash
# 1. 全局安装MCP工具
npm install -g trae-openspec-mcp

# 2. 在任何目录启动服务器
trae-openspec-mcp

# 3. 在 Trae 中配置 MCP 服务器
{
  "mcpServers": {
    "trae-openspec-mcp": {
      "command": "npx",
      "args": ["-y", "trae-openspec-mcp"]
    }
  }
}
```

## 本地文件说明
- `安装与测试计划.md`：详细的安装与测试步骤，含代理设置与故障排查。
- `output/`：测试生成的规范与示例代码输出目录。