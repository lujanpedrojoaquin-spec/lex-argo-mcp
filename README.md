# LEX ARGO · Conector MCP de jurisprudencia y normativa argentina

[English](README.en.md) · [Referencia técnica](REFERENCIA.md) · [Configuración MCP](server.json) · [Guía oficial](https://lexargo.com.ar/conector-ia)

Buscá fallos y normas de Argentina desde Claude, ChatGPT u otro cliente compatible con [Model Context Protocol](https://modelcontextprotocol.io/). El conector es público y de solo lectura. No requiere una cuenta de LEX ARGO, una clave de API ni instalación local.

**El conector no da acceso a la plataforma LEX ARGO.** No inicia sesión, abre expedientes privados ni permite modificar datos. Para usar la plataforma completa, [probá LEX ARGO](https://lexargo.com.ar/prueba).

## Dirección de conexión

```text
https://lexargo.com.ar/mcp
```

| Campo | Valor |
| --- | --- |
| Nombre | LEX ARGO |
| Transporte | Streamable HTTP |
| Autenticación | Ninguna |

## Cómo conectarlo

### Claude

1. Abrí **Configuración → Conectores** y elegí **Agregar conector personalizado**.
2. Ingresá **LEX ARGO** y pegá la dirección de conexión. Dejá vacíos los campos de OAuth.
3. Guardá el conector y activalo desde el menú de conectores de una conversación nueva.

### ChatGPT

1. En la versión web, abrí **Configuración → Aplicaciones**. Si tu cuenta lo requiere, habilitá **Modo desarrollador** en la configuración avanzada de aplicaciones.
2. Elegí **Crear aplicación** o **Agregar conector**. Ingresá **LEX ARGO**, pegá la dirección y elegí **Sin autenticación**.
3. Revisá la dirección, guardá la configuración y seleccioná **LEX ARGO** desde el menú **+** de un chat nuevo.

Los nombres de los menús y la disponibilidad de conectores personalizados dependen del asistente, tu plan y los permisos de tu organización.

## Qué podés buscar

El conector ofrece únicamente dos herramientas de solo lectura. Podés comprobar sus nombres y parámetros con `tools/list`.

| Búsqueda | Ejemplo de consulta |
| --- | --- |
| [Fallos](REFERENCIA.md#fallos) · `buscar_jurisprudencia` | Usá LEX ARGO para buscar tres fallos de Mendoza sobre daño moral. Indicá el tribunal, la fecha y el enlace oficial de cada fallo. |
| [Normas](REFERENCIA.md#normas) · `buscar_normativa` | Buscá la Ley 24.240 de Defensa del Consumidor con LEX ARGO. Mostrá la fuente oficial e indicá qué versión del texto encontraste. |

La cobertura incluye jurisprudencia de Mendoza, fichas y sumarios de la Corte Suprema de Justicia de la Nación y consultas en otras jurisdicciones según disponibilidad. Para normativa, se consultan fuentes nacionales y de Mendoza.

**Antes de citar**, abrí el documento oficial. Verificá el tribunal, la fecha y el pasaje del fallo o la vigencia de la norma para tu caso. Si falta el enlace, pedí al asistente que marque la fuente como pendiente de verificación. Una búsqueda sin resultados no demuestra que el documento no exista.

## Privacidad y licencia

Usá términos jurídicos generales. Evitá nombres, DNI, claves, documentos reservados y datos de clientes. Las búsquedas en vivo pueden enviar términos a un sitio judicial o a SAIJ. Revisá también la política de datos de tu asistente.

La [licencia MIT](LICENSE) cubre la documentación y la configuración publicadas en este repositorio. El servicio remoto y las fuentes consultadas conservan sus propias condiciones.

[Privacidad](https://lexargo.com.ar/privacidad) · [Términos](https://lexargo.com.ar/terminos) · [Referencia en texto plano](https://lexargo.com.ar/conector-ia.txt)
