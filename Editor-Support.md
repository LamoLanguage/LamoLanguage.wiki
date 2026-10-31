# Editor Support

Lamo provides a language server (`lamo-lsp`) and a Visual Studio Code extension.

## Language server features

The server provides diagnostics, completions, hover information, go-to-definition, document symbols, signature help, and document highlights. Standard-library sources are embedded with the language server for editor navigation.

## Visual Studio Code

The extension provides syntax highlighting and connects to the language server. It bundles a prebuilt server for Linux x64. On another platform, build `lamo-lsp` for that platform and configure its path in VS Code settings:

```json
{
  "lamo.server.path": "/path/to/lamo-lsp"
}
```

| Setting | Purpose |
| --- | --- |
| `lamo.server.path` | Use a custom language-server executable; empty uses the bundled server. |
| `lamo.trace.server` | Trace language-server communication for troubleshooting. |

Consult the repository's VS Code extension README and release notes for current packaging and platform support.
