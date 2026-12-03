# Práctica 2: Ver el protocolo MCP por dentro

## 1. Descripción

Esta práctica explora el funcionamiento interno del **Model Context Protocol (MCP)** observando e implementando el intercambio real de mensajes **JSON-RPC 2.0** sobre el transporte `stdio`, sin un agente de IA de por medio. Primero se inspecciona una sesión mediante el **MCP Inspector** y después se construye y amplía un cliente mínimo en Node.js (`cliente_mcp.mjs`) sin dependencias externas para analizar las fases del protocolo, el descubrimiento e invocación de herramientas, la diferencia entre errores de protocolo y errores de ejecución, y la representación de la traza en un diagrama de secuencia.

**Entorno utilizado:**
- **Sistema operativo:** macOS 26.5.1
- **Node.js:** v22.23.5
- **MCP Inspector:** `@modelcontextprotocol/inspector` v2.17.0
- **Servidor MCP:** `@modelcontextprotocol/server-filesystem` v1.0.0 (`secure-filesystem-server` 1.0.0)
- **Git:** 2.50.1

---

## 2. Requisitos y reproducción

### Requisitos
- **Node.js 22.19 o superior** (probado con `v22.23.5`).
- **Navegador web** (Chrome, Edge o Firefox) para usar la interfaz del MCP Inspector.
- **Git** para clonar y gestionar el repositorio.
- **Conexión a internet** la primera vez que `npx` descargue `@modelcontextprotocol/inspector` y `@modelcontextprotocol/server-filesystem`.

### Pasos para reproducir
1. Clona el repositorio y entra en la carpeta del proyecto:
   ```bash
   git clone https://github.com/TU_USUARIO/practica2-mcp.git
   cd practica2-mcp
   ```
2. Verifica las versiones instaladas:
   ```bash
   node --version
   git --version
   ```
3. **(Actividad A)** Lanza el MCP Inspector usando la configuración en `mcp.json`:
   ```bash
   npx -y "@modelcontextprotocol/inspector" --config mcp.json
   ```
   Abre la URL mostrada en la terminal (por ejemplo `http://127.0.0.1:6274` con su token), conecta el servidor `filesystem`, ejecuta `list_directory` sobre `datos` y exporta el historial a `salida/historial_inspector.json`.
4. **(Actividades B y C)** Ejecuta el cliente MCP mínimo para generar la traza completa de 13 mensajes en `salida/traza.jsonl`:
   ```bash
   node cliente_mcp.mjs
   ```

---

## 3. Actividad A

> **Nota:** Esta sección queda lista para rellenar y verificar con los valores exactos de `salida/historial_inspector.json` una vez exportado desde el Inspector.

### Tabla de mensajes del Inspector (orden cronológico)

| # | Dirección | Método | Tipo (solicitud / notificación) |
| :-: | :--- | :--- | :--- |
| 1 | `CLIENT -> SERVER` | `initialize` | Solicitud |
| 2 | `CLIENT -> SERVER` | `notifications/initialized` | Notificación |
| 3 | `SERVER -> CLIENT` | *(verificar en `salida/historial_inspector.json`, ej. `roots/list`)* | Solicitud |
| 4 | `CLIENT -> SERVER` | *(verificar en `salida/historial_inspector.json`, ej. `tools/list`)* | Solicitud |
| 5 | `CLIENT -> SERVER` | *(verificar en `salida/historial_inspector.json`, ej. `resources/list`)* | Solicitud |
| 6 | `CLIENT -> SERVER` | *(verificar en `salida/historial_inspector.json`, ej. `resources/templates/list`)* | Solicitud |
| 7 | `CLIENT -> SERVER` | `tools/call` (`list_directory`) | Solicitud |

### Datos de la inicialización (`initialize`)
- **Versión del protocolo propuesta por el cliente:** *(verificar en `salida/historial_inspector.json`)*
- **Versión del protocolo aceptada por el servidor:** *(verificar en `salida/historial_inspector.json`)*
- **Nombre y versión del servidor (`serverInfo`):** *(verificar en `salida/historial_inspector.json`, esperado: `secure-filesystem-server` `1.0.0`)*
- **Capacidades declaradas por el servidor:** *(verificar en `salida/historial_inspector.json`)*
- **Capacidades declaradas por el cliente (Inspector):** *(verificar en `salida/historial_inspector.json`)*
- **Solicitud enviada del servidor al cliente:** *(verificar en `salida/historial_inspector.json`, p. ej. `roots/list`)*

### Evidencias
![Inspector conectado](evidencias/01_conectado.png)

![Ejecución de list_directory](evidencias/02_list_directory.png)

---

## 4. Actividad B

### Tabla de los 7 primeros mensajes de `salida/traza.jsonl`

| # | Dirección | Método o contenido | Tipo de mensaje | `id` |
| :-: | :--- | :--- | :--- | :-: |
| 1 | `CLIENTE -> SERVIDOR` | `initialize` (`protocolVersion`: `"2025-06-18"`, `capabilities`: `{}`, `clientInfo`: `cliente-minimo` `1.0.0`) | Solicitud | `1` |
| 2 | `SERVIDOR -> CLIENTE` | `result` (`protocolVersion`: `"2025-06-18"`, `capabilities`: `tools.listChanged: true`, `serverInfo`: `secure-filesystem-server` `1.0.0`) | Respuesta | `1` |
| 3 | `CLIENTE -> SERVIDOR` | `notifications/initialized` | Notificación | *(sin `id`)* |
| 4 | `CLIENTE -> SERVIDOR` | `tools/list` (`params`: `{}`) | Solicitud | `2` |
| 5 | `SERVIDOR -> CLIENTE` | `result` (lista de 14 herramientas disponibles en el servidor) | Respuesta | `2` |
| 6 | `CLIENTE -> SERVIDOR` | `tools/call` (`name`: `"list_directory"`, `arguments`: `{"path":"datos"}`) | Solicitud | `3` |
| 7 | `SERVIDOR -> CLIENTE` | `result` (`"[FILE] calificaciones.csv"`) | Respuesta | `3` |

### Descripción de la herramienta `list_directory`

De acuerdo con la definición real registrada en la respuesta a `tools/list` (línea 5 de `salida/traza.jsonl`):

- **Descripción:** `list_directory` (*List Directory*) sirve para obtener un listado detallado de todos los archivos y subdirectorios contenidos en una ruta indicada. Cada elemento del resultado se identifica claramente con los prefijos `[FILE]` para archivos y `[DIR]` para directorios, facilitando la inspección de la estructura de carpetas. Únicamente puede operar dentro de los directorios permitidos al servidor.
- **Parámetros exigidos por `inputSchema`:** Define un objeto JSON (esquema `draft/2020-12`) con una única propiedad `path` de tipo `string`, la cual es obligatoria (`"required": ["path"]`). Su `outputSchema` espera un objeto con el campo obligatorio `content` de tipo `string` y sin propiedades adicionales.
- **Anotaciones (`annotations` y `execution`):**
  - `readOnlyHint: true`: indica que es una herramienta de solo lectura que no modifica el sistema de archivos.
  - `openWorldHint: false`: indica que no interactúa con un entorno abierto externo, sino con un conjunto acotado de rutas locales permitidas.
  - `execution.taskSupport: "forbidden"`: indica que no admite ejecución como tarea asíncrona de larga duración.

---

## 5. Actividad C

### Código agregado en `cliente_mcp.mjs`

Se añadieron tres solicitudes antes del cierre de `servidor.stdin.end()`:

```javascript
// Actividad C: tres solicitudes adicionales (total 13 mensajes).
// 1) Lectura CORRECTA: read_text_file sobre calificaciones.csv (dentro del directorio permitido).
await solicitar('tools/call', {
  name: 'read_text_file',
  arguments: { path: 'datos/calificaciones.csv' },
});

// 2) Lectura PROHIBIDA: intentar leer fuera del directorio permitido.
await solicitar('tools/call', {
  name: 'read_text_file',
  arguments: {
    path: process.platform === 'win32' ? 'C:/Windows/win.ini' : '/etc/hosts',
  },
});

// 3) Método que NO EXISTE en el protocolo MCP.
await solicitar('herramientas/inventada', {});
```

### Respuestas fallidas obtenidas en `salida/traza.jsonl`

1. **Lectura prohibida (`/etc/hosts`, línea 11 de `salida/traza.jsonl`):**
```json
{"direccion":"SERVIDOR -> CLIENTE","mensaje":{"result":{"content":[{"type":"text","text":"Access denied - path outside allowed directories: /etc/hosts not in /Users/TU_USUARIO/Downloads/practica2-mcp"}],"isError":true},"jsonrpc":"2.0","id":5}}
```

2. **Método inexistente (`herramientas/inventada`, línea 13 de `salida/traza.jsonl`):**
```json
{"direccion":"SERVIDOR -> CLIENTE","mensaje":{"jsonrpc":"2.0","id":6,"error":{"code":-32601,"message":"Method not found"}}}
```

### Diferencia entre error de protocolo y error de ejecución de herramienta

- **Error de ejecución de herramienta (`id: 5`):** La petición `tools/call` era sintáctica y protocolariamente válida, por lo que el servidor sí invocó `read_text_file`. Al fallar por seguridad (ruta `/etc/hosts` fuera del directorio permitido), el servidor devuelve una respuesta JSON-RPC normal con el campo **`result`**, pero incluye la bandera **`"isError": true`** y explica el motivo dentro de `result.content[0].text`.
- **Error de protocolo (`id: 6`):** La petición usó un método (`herramientas/inventada`) que no existe en la especificación MCP. El servidor no puede atender la solicitud y responde con el campo **`error`** en lugar de `result`, incluyendo el código estándar JSON-RPC 2.0 **`"code": -32601`** y **`"message": "Method not found"`**.

---

## 6. Actividad D

### Tabla comparativa: Inspector vs Cliente mínimo

| Aspecto | Inspector | Cliente mínimo |
| :--- | :--- | :--- |
| **Nombre y versión del cliente (`clientInfo`)** | *(verificar en `salida/historial_inspector.json`)* | `cliente-minimo` (`1.0.0`) |
| **Versión del protocolo que propuso el cliente** | *(verificar en `salida/historial_inspector.json`)* | `2025-06-18` |
| **Versión del protocolo que respondió el servidor** | *(verificar en `salida/historial_inspector.json`)* | `2025-06-18` |
| **Capacidades que declaró el cliente** | *(verificar en `salida/historial_inspector.json`, suele incluir `roots` / `sampling`)* | `{}` (ninguna) |
| **¿El servidor envió una solicitud al cliente? ¿Cuál?** | *(verificar en `salida/historial_inspector.json`, p. ej. `roots/list`)* | No envió ninguna solicitud al cliente |

### Explicación del comportamiento del servidor
Durante la fase de inicialización (`initialize`), cliente y servidor intercambian las capacidades que cada uno soporta. Un cliente completo como el Inspector declara capacidades opcionales (como `roots`), lo que habilita al servidor para enviar solicitudes hacia el cliente (por ejemplo `roots/list`) con el fin de conocer los directorios raíz que el cliente expone. En contraste, `cliente-minimo` envía `capabilities: {}`, indicando que no soporta capacidades adicionales; por ello el servidor se limita a responder con sus propias capacidades (`tools.listChanged: true`) y no inicia solicitudes hacia el cliente.

### Resultado del experimento con `protocolVersion: '1999-01-01'`
Al enviar una solicitud `initialize` proponiendo una versión inexistente (`'1999-01-01'`) al servidor `@modelcontextprotocol/server-filesystem` `1.0.0`, el servidor no devuelve un error de protocolo; siguiendo la negociación de versiones de MCP, responde en `result.protocolVersion` con la versión soportada por el servidor: `"2025-11-25"`. Tras comprobarlo, se mantuvo `'2025-06-18'` en `cliente_mcp.mjs` para conservar la traza de 13 mensajes de la Actividad C.

---

## 7. Actividad E

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor

    Note over C,S: Inicializacion
    C->>S: initialize (id 1)
    S-->>C: result version 2025-06-18, capacidades e identidad (id 1)
    C-)S: notifications/initialized (sin id)

    Note over C,S: Operacion
    C->>S: tools/list (id 2)
    S-->>C: result lista de 14 herramientas (id 2)
    C->>S: tools/call list_directory datos (id 3)
    S-->>C: result [FILE] calificaciones.csv (id 3)
    C->>S: tools/call read_text_file datos/calificaciones.csv (id 4)
    S-->>C: result contenido de calificaciones.csv (id 4)
    C->>S: tools/call read_text_file /etc/hosts (id 5)
    S-->>C: result isError true - ERROR DE EJECUCION DE HERRAMIENTA (id 5)
    C->>S: herramientas/inventada (id 6)
    S-->>C: error code -32601 Method not found - ERROR DE PROTOCOLO (id 6)

    Note over C,S: Cierre
    Note over C,S: Cliente cierra stdin y el servidor termina
```

---

## 8. Problemas encontrados

- **Diferencias de versión respecto a la guía:** La guía fue comprobada originalmente en Windows 11 con Node.js `v24.12.0`, MCP Inspector `2.13.0` y `@modelcontextprotocol/server-filesystem` `2.2.0`. En este entorno (`macOS 26.5.1`) se ejecutó con Node.js `v22.23.5`, Inspector `2.17.0` y `server-filesystem` `1.0.0`. No hubo incompatibilidades en el cliente mínimo ni en la traza JSON-RPC.
- **Lanzamiento del proceso hijo y carpeta `salida/`:** En `cliente_mcp.mjs` se verificó que la carpeta `salida/` se crea automáticamente con `mkdirSync('salida', { recursive: true })` y se invocó `spawn('npx', ['-y', '@modelcontextprotocol/server-filesystem', '.'], { stdio: ['pipe', 'pipe', 'inherit'] })` sin `shell: true`, evitando problemas de interpretación de argumentos en terminal.
- **Privacidad de rutas locales en `salida/traza.jsonl`:** En el mensaje 11 (`id: 5`), el error de acceso denegado del servidor incluye la ruta absoluta del proyecto junto con el nombre de usuario del sistema (`/Users/<usuario>/Downloads/practica2-mcp`). Si en `salida/traza.jsonl` aparece la ruta con el usuario del sistema, se reemplaza por `TU_USUARIO` antes de publicar el repositorio para no exponer información personal.
- **Archivos de Actividad A pendientes de adjuntar:** Antes de publicar, se debe verificar que `salida/historial_inspector.json` y las capturas `evidencias/01_conectado.png` y `evidencias/02_list_directory.png` estén guardadas (recortando la barra de direcciones para no exponer la clave de acceso del Inspector).

---

## 9. Fuentes

- Especificación de MCP: https://modelcontextprotocol.io/specification
- Especificación de JSON-RPC 2.0: https://www.jsonrpc.org/specification
- MCP Inspector: https://github.com/modelcontextprotocol/inspector
- Servidor `filesystem`: https://github.com/modelcontextprotocol/servers
- Diagramas de secuencia en Mermaid: https://mermaid.js.org/syntax/sequenceDiagram.html
