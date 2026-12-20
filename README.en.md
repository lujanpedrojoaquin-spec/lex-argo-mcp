# LEX ARGO · MCP server for Argentine case law and legislation

[Español](README.md) · [Official guide](https://lexargo.com.ar/conector-ia) · [Technical reference and curl examples](REFERENCIA.md)

LEX ARGO provides a public, read-only [Model Context Protocol](https://modelcontextprotocol.io/) server for searching Argentine court decisions and legislation. It also reports the coverage and update date of its legal collections.

## Connect

Add a remote MCP server named **LEX ARGO** to a compatible client such as ChatGPT or Claude. Use Streamable HTTP and select **no authentication**. The server requires neither a LEX ARGO account nor an API key. Your client or organization may restrict remote connectors.

```text
https://lexargo.com.ar/mcp
```

After enabling the connector, try a question that contains no personal or confidential data.

> Use LEX ARGO to find up to three decisions from Mendoza on “daño moral”. List each court, decision date and official link. Flag missing information.

## Public tools

| Tool | Scope | Verification |
| --- | --- | --- |
| [`buscar_jurisprudencia`](REFERENCIA.md#fallos) | Anonymized decisions from Mendoza and summaries and records from the Argentine Supreme Court. Live searches in other provinces and Buenos Aires City depend on source availability. | Open `resultados[].enlace_oficial` and check the original decision. |
| [`buscar_normativa`](REFERENCIA.md#normas) | National and Mendoza legal digests, the Mendoza Official Gazette and national administrative records from Infoleg. | Read `bases[].resultados[].enlace_oficial` and verify the version applicable on the relevant date. |
| [`estadisticas_corpus`](REFERENCIA.md#cobertura) | Coverage by jurisdiction and category. Specify a jurisdiction to retrieve its sources. | Check `actualizado` and `fuentes[].enlace` before citing figures. |

These fields are relative to `result.structuredContent`. The [technical reference](REFERENCIA.md) includes the initialization sequence, tool discovery and a request for each tool. The server expects JSON-RPC 2.0 over HTTP POST. Opening the endpoint in a browser sends GET and returns HTTP 405.

## Responsible use

Check every legal citation against the primary source. A missing result does not establish that a decision or law does not exist. If you used this tool, you can identify the [LEX ARGO MCP connector](https://lexargo.com.ar/conector-ia), tool name, jurisdiction and search date in a separate research note.

Live provincial searches may forward terms to a court website or SAIJ. Keep personal information, credentials and confidential records out of queries. Legal research requires professional review.

[Plain-text reference](https://lexargo.com.ar/conector-ia.txt) · [Privacy](https://lexargo.com.ar/privacidad) · [Terms](https://lexargo.com.ar/terminos) · [Contact](mailto:contacto@lexargo.com.ar)
