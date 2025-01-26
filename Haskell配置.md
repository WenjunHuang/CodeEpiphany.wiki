在大多数平台中，Haskell 的解决方案是独立的可执行程序。因此，使用 `stack` 或 `cabal` 来设置项目可能会非常不方便。最好的方法是使用 `cabal` 命令创建一个临时环境。具体步骤如下：

1. **安装支持的包**：  
   在您的项目文件夹中，运行以下命令以安装必要的包：  
   ```bash
   cabal install xxx --package-env .
   ```  
   将 `xxx` 替换为平台支持的包名称。  

2. **验证安装**：  
   通过检查 `cabal list` 或类似工具的输出，确保包已正确安装。

### 建议：使用 [Haskell LSP 插件](https://plugins.jetbrains.com/plugin/24123-haskell-lsp)