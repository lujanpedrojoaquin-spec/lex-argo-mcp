# LEX ARGO · MCP connector for Argentine case law and legislation

[Español](README.md) · [Technical reference in Spanish](REFERENCIA.md) · [MCP configuration](server.json) · [Official guide](https://lexargo.com.ar/conector-ia)

Search Argentine court decisions and legislation from Claude, ChatGPT or another [Model Context Protocol](https://modelcontextprotocol.io/) client. This public, read-only connector requires no LEX ARGO account, API key or local installation.

**The connector does not grant access to the LEX ARGO platform.** It cannot sign you in, open private case files or modify records. To use the full platform, [try LEX ARGO](https://lexargo.com.ar/prueba).

## Connection URL

```text
https://lexargo.com.ar/mcp
```

| Setting | Value |
| --- | --- |
| Name | LEX ARGO |
| Transport | Streamable HTTP |
| Authentication | None |

## Connect your assistant

### Claude

1. Open **Settings → Connectors** and choose **Add custom connector**.
2. Enter **LEX ARGO** and paste the connection URL. Leave OAuth fields blank.
3. Save the connector and enable it from the connectors menu in a new conversation.

### ChatGPT

1. On the web, open **Settings → Apps**. If your account requires it, enable **Developer mode** in the advanced settings for apps.
2. Choose **Create app** or **Add connector**. Enter **LEX ARGO**, paste the connection URL and select **No authentication**.
3. Check the URL, save the configuration and select **LEX ARGO** from the **+** menu in a new chat.

Menu labels and access to custom connectors vary by client, plan and organization policy.

## What you can search

The connector offers exactly two read-only tools. Use `tools/list` to check their names and parameters.

| Search | Example question |
| --- | --- |
| [Court decisions](REFERENCIA.md#fallos) · `buscar_jurisprudencia` | Use LEX ARGO to find three Mendoza decisions on “daño moral”. Give the court, date and official link for each decision. |
| [Legislation](REFERENCIA.md#normas) · `buscar_normativa` | Use LEX ARGO to find Argentina’s Consumer Protection Law 24,240. Show the official source and identify the version of the law you found. |

Case law coverage includes Mendoza, records and summaries from the Argentine Supreme Court, and other jurisdictions when live sources are available. Legislative sources cover national law and Mendoza.

**Before citing a result**, open the official document. Check the court, date and quoted passage, or verify which version of the law applied on the relevant date. Flag any missing source links. An empty result does not establish that a document does not exist.

## Privacy and license

Use general legal terms. Keep names, personal identifiers, credentials, client information and confidential documents out of queries. Live searches may send search terms to a court website or SAIJ. Check your assistant’s data policy as well.

The [MIT license](LICENSE) covers the documentation and configuration published in this repository. The remote service and the original sources retain their own terms.

[Privacy](https://lexargo.com.ar/privacidad) · [Terms](https://lexargo.com.ar/terminos) · [Plain-text reference](https://lexargo.com.ar/conector-ia.txt)
