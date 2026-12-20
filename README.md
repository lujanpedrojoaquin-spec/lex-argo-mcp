# LEX ARGO · Conector MCP para jurisprudencia y normativa argentina

[Guía oficial](https://lexargo.com.ar/conector-ia) · [Referencia técnica y ejemplos](REFERENCIA.md) · [English](README.en.md)

**LEX ARGO** ofrece un servidor remoto de [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) para buscar fallos y normas de Argentina, consultar la cobertura por jurisdicción y localizar la fuente oficial de cada documento. Funciona en modo de solo lectura con clientes compatibles, entre ellos ChatGPT y Claude.

## Conexión rápida

Copiá esta dirección en la configuración de servidores MCP remotos de tu asistente.

```text
https://lexargo.com.ar/mcp
```

| Configuración | Valor |
| --- | --- |
| Nombre | LEX ARGO |
| Transporte | Streamable HTTP |
| Autenticación | Ninguna. Sin cuenta de LEX ARGO ni clave de API |
| Permisos | Solo lectura de fuentes públicas |
| Instalación local | No requiere descargar ni ejecutar un servidor |

En **ChatGPT**, abrí Configuración y buscá Aplicaciones o Conectores. Agregá un conector personalizado con la dirección anterior y elegí «Sin autenticación». Si tu cuenta lo requiere, habilitá el modo para desarrolladores.

En **Claude**, abrí Configuración → Conectores y agregá un conector personalizado. Pegá la dirección y dejá vacíos los campos de OAuth.

Guardá el conector y seleccionalo en la conversación. La disponibilidad depende del cliente, el plan y los permisos de tu organización. Si querés probarlo desde una terminal, seguí la [secuencia de seis mensajes con curl](REFERENCIA.md).

## Qué podés consultar

| Herramienta | Cobertura | Qué comprobar |
| --- | --- | --- |
| [`buscar_jurisprudencia`](REFERENCIA.md#fallos) | Resoluciones anonimizadas de Mendoza y fichas y sumarios de la Corte Suprema de Justicia de la Nación. En otras provincias y CABA, búsqueda en vivo según disponibilidad. | Tribunal, fecha, identificador, pasaje y enlace oficial. |
| [`buscar_normativa`](REFERENCIA.md#normas) | Digestos nacionales y de Mendoza, Boletín Oficial de Mendoza y fichas de normativa administrativa nacional de Infoleg. | Jurisdicción, número y texto vigente a la fecha del caso. |
| [`estadisticas_corpus`](REFERENCIA.md#cobertura) | Cantidades por jurisdicción y categoría, fecha de actualización y fuentes de la jurisdicción solicitada. | Fecha de corte y alcance de los datos. |

Para buscar sin un cliente MCP también podés abrir [Jurisprudencia](https://lexargo.com.ar/jurisprudencia) o [Digestos](https://lexargo.com.ar/digestos).

## Tres preguntas para empezar

**Fallos de Mendoza**

> Usá LEX ARGO para buscar tres fallos de Mendoza sobre daño moral. Indicá el tribunal, la fecha y el enlace oficial de cada resultado. Señalá los datos que falten.

**Normativa nacional**

> Buscá con LEX ARGO la Ley 24.240 de defensa del consumidor. Mostrá el enlace oficial y explicá qué falta verificar para establecer la versión aplicable a una fecha determinada.

**Cobertura de una jurisdicción**

> Consultá las estadísticas de LEX ARGO para Mendoza. Indicá la fecha de actualización y las fuentes disponibles. Separá los totales de los datos que se consultan en vivo.

## Cómo verificar y citar

Abrí el documento oficial antes de usar una cita. Un sumario puede omitir partes relevantes de la decisión. Si el enlace falta o no abre, dejá constancia de que la verificación está pendiente. Una lista vacía tampoco demuestra que el documento no exista.

Para documentar cómo encontraste un material, podés añadir una nota junto a la cita de la fuente original.

> Consulta realizada con el [conector MCP de LEX ARGO](https://lexargo.com.ar/conector-ia) el [fecha], mediante [herramienta], en [jurisdicción].

## Privacidad

Usá términos jurídicos generales. Omití nombres, DNI, claves, documentos reservados y datos de expedientes privados. Las búsquedas provinciales en vivo pueden enviar los términos al sitio judicial correspondiente o a SAIJ. Revisá también la política de datos de tu asistente.

Este repositorio contiene documentación de uso. El conector ofrece información jurídica de fuentes públicas y requiere revisión profesional.

[Referencia en texto plano](https://lexargo.com.ar/conector-ia.txt) · [Privacidad](https://lexargo.com.ar/privacidad) · [Términos](https://lexargo.com.ar/terminos) · [Contacto](mailto:contacto@lexargo.com.ar)
