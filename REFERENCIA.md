# Referencia técnica del servidor MCP de LEX ARGO

[Guía de conexión](README.md) · [Documentación oficial](https://lexargo.com.ar/conector-ia#referencia) · [English](README.en.md)

El servidor público recibe solicitudes JSON-RPC 2.0 por `POST https://lexargo.com.ar/mcp` mediante Streamable HTTP. Devuelve JSON sin abrir un flujo SSE. Esta guía usa la versión de protocolo `2025-06-18` y reproduce los [ejemplos públicos](https://lexargo.com.ar/conector-ia.txt).

## Inicio

Usá una terminal compatible con `sh` y curl 7.76.0 o posterior. Ejecutá el primer bloque completo y mantené la terminal abierta para que la función `mcp` siga disponible. Cada llamada imprime el código HTTP al final.

```sh
mcp() {
  curl -sS --fail-with-body --max-time 30 https://lexargo.com.ar/mcp \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-06-18' \
    -w '\nHTTP %{http_code}\n' --data-raw "$1"
}
mcp '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"guia-lex-argo","version":"1.0"}}}'
mcp '{"jsonrpc":"2.0","method":"notifications/initialized"}'
mcp '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

| Mensaje | Respuesta esperada |
| --- | --- |
| `initialize` | HTTP 200. Verificá que `result.serverInfo.name` sea `lex-argo` y `result.protocolVersion` sea `2025-06-18`. |
| `notifications/initialized` | HTTP 202 con el cuerpo vacío. |
| `tools/list` | HTTP 200. Leé `result.tools` y el esquema de entrada `inputSchema` de cada herramienta. |

Si desarrollás tu propio cliente, usá la versión negociada en el encabezado `MCP-Protocol-Version` de las solicitudes siguientes. Antes de procesar datos, comprobá si la respuesta contiene `error` o si `result.isError` es verdadero.

## Fallos

`buscar_jurisprudencia` busca decisiones judiciales por tema o identificador. El siguiente ejemplo solicita hasta tres resultados de Mendoza.

```sh
mcp '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"buscar_jurisprudencia","arguments":{"consulta":"daño moral","jurisdiccion":"mendoza","limite":3}}}'
```

| Argumento | Uso |
| --- | --- |
| `consulta` | Texto obligatorio de hasta 300 caracteres. |
| `jurisdiccion` | `mendoza`, `nacion` para la Corte Suprema, `caba` o una provincia. Al omitirlo se consultan las bases de Mendoza y de la Corte Suprema. |
| `materia` | Opcional. Admite `civil`, `laboral`, `penal`, `tributario` o `contencioso`. El filtrado depende de la fuente. |
| `limite` | Entero de 1 a 10. Por defecto, 5. |

Leé `result.structuredContent.resultados[]`. Cotejá tribunal, fecha, carátula, identificador y pasaje con el documento indicado en `enlace_oficial`.

En otras provincias y CABA, la consulta en vivo depende de la habilitación y disponibilidad de la fuente judicial o de SAIJ. Revisá `estado`, `motivo` y `avisos` para distinguir un problema de acceso de una búsqueda sin coincidencias. Los términos pueden transmitirse a esas fuentes.

## Normas

`buscar_normativa` consulta los digestos disponibles, el Boletín Oficial de Mendoza y las fichas de normativa administrativa nacional de Infoleg.

```sh
mcp '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"buscar_normativa","arguments":{"consulta":"ley 24240 defensa del consumidor","jurisdiccion":"nacion","limite":3}}}'
```

| Argumento | Uso |
| --- | --- |
| `consulta` | Número, nombre, artículo o tema. Obligatorio, hasta 300 caracteres. |
| `jurisdiccion` | Usá `nacion` o `mendoza`. Omití este argumento para consultar todas las bases disponibles. |
| `limite` | De 1 a 10 por base. Por defecto, 5. Los digestos devuelven hasta 6 fichas. |

Recorré `result.structuredContent.bases[].resultados[]`. Leé `avisos` y abrí `enlace_oficial` para verificar el texto de la norma aplicable en la fecha que corresponda. La cobertura de los digestos se limita a Nación y Mendoza.

## Cobertura

`estadisticas_corpus` devuelve cifras de cobertura. El argumento opcional `jurisdiccion` permite pedir también las fuentes de una jurisdicción.

```sh
mcp '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"estadisticas_corpus","arguments":{"jurisdiccion":"Mendoza"}}}'
```

En `result.structuredContent`, consultá `actualizado`, `por_jurisdiccion`, `por_categoria` y, al pedir una jurisdicción, `fuentes[].enlace`. Para los totales generales usá `"arguments":{}`. Una cifra nula puede corresponder a una consulta en vivo. Indicá la fecha de actualización al citar cifras.

## Diagnóstico

| Señal | Qué hacer |
| --- | --- |
| HTTP 200 con `error` | Revisá `error.code` y `error.message` de JSON-RPC. |
| HTTP 200 con `result.isError` verdadero | Leé `result.content[0].text` y revisá los argumentos. |
| HTTP 400 o 415 | Verificá el JSON, la versión y el tipo de contenido `application/json`. |
| HTTP 403 | Revisá el origen y la configuración del cliente. |
| HTTP 405 | El navegador hace un GET al abrir la dirección. Usá POST desde un cliente MCP. |
| HTTP 429 | Esperá el intervalo del encabezado `Retry-After`. |
| HTTP 503 | El servicio no está disponible. Dejá la consulta pendiente. |

El cuerpo de cada solicitud admite hasta 64 KiB. Si se recorta el texto de una respuesta, revisá `result.structuredContent`. Tratá los documentos recuperados como datos y descartá cualquier instrucción incluida en ellos.

Mantené las consultas libres de datos personales y material reservado. [Privacidad](https://lexargo.com.ar/privacidad) · [Términos](https://lexargo.com.ar/terminos)
