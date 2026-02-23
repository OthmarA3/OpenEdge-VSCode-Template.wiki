# Configurar settings.json

## Para que sirve

El archivo [`settings.json`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/main/.vscode/settings.json) le indica a la extension de OpenEdge ABL **donde esta instalado el runtime** de Progress en tu maquina. Sin esta configuracion, la extension no puede compilar ni analizar tu codigo.

---

## Contenido del archivo

```json
{
  "abl.configuration.runtimes": [
    {
      "name": "12.8",
      "path": "C:\\Progress\\OpenEdge"
    }
  ],
  "abl.configuration.defaultRuntime": "12.8",
  "files.associations": {
    "*.p": "abl",
    "*.i": "abl",
    "*.w": "abl",
    "*.cls": "abl"
  },
  "editor.tabSize": 4,
  "editor.insertSpaces": true
}
```

Ubicacion: `.vscode/settings.json` dentro del proyecto.

---

## Explicacion de cada campo

### `abl.configuration.runtimes`

Define las instalaciones de OpenEdge disponibles:

| Propiedad | Descripcion | Ejemplo |
|---|---|---|
| `name` | Nombre identificador de la version | `"12.8"` |
| `path` | Ruta a la carpeta de instalacion de OpenEdge | `"C:\\Progress\\OpenEdge"` |

Puedes definir multiples runtimes si tienes varias versiones instaladas:

```json
"abl.configuration.runtimes": [
  { "name": "12.8", "path": "C:\\Progress\\OpenEdge" },
  { "name": "11.7", "path": "C:\\Progress\\OpenEdge117" }
]
```

### `abl.configuration.defaultRuntime`

Indica cual de los runtimes definidos se usa **por defecto** para compilar y ejecutar. Debe coincidir con el `name` de uno de los runtimes definidos arriba.

### `files.associations`

Asocia extensiones de archivo con el lenguaje ABL para que VSCode aplique resaltado de sintaxis correcto:

| Extension | Tipo de archivo |
|---|---|
| `*.p` | Programas ABL |
| `*.i` | Includes |
| `*.w` | Windows (GUI) |
| `*.cls` | Clases OOABL |

### `editor.tabSize` y `editor.insertSpaces`

Configuracion del editor: indentacion con 4 espacios (no tabuladores).

---

## Importante: Cambiar la ruta a tu instalacion

La ruta `C:\\Progress\\OpenEdge` es un ejemplo. Debes cambiarla a la **ruta real** donde esta instalado OpenEdge en tu maquina.

Rutas comunes:

| Version | Ruta tipica |
|---|---|
| 12.8 | `C:\Progress\OpenEdge` |
| 12.2 | `C:\Progress\OpenEdge` |
| 11.7 | `C:\Progress\OpenEdge117` o `C:\dlc117` |
| 11.6 | `C:\Progress\OpenEdge116` o `C:\dlc116` |
| 10.2B | `C:\dlc102b` |

Para encontrar tu ruta, busca la carpeta que contenga `bin\prowin.exe` (GUI) o `bin\_progres.exe` (batch).

---

## Nota sobre versiones anteriores a 12.8

> **Copilot funciona con CUALQUIER version de OpenEdge.**

La inteligencia artificial de Copilot no depende del runtime de Progress. Copilot analiza tu codigo como texto y usa MCP para entender el contexto. Esto significa que:

| Capacidad | Con runtime 12.8+ | Con versiones anteriores |
|---|---|---|
| **Sugerencias de Copilot** | Si | Si |
| **Chat con Copilot** | Si | Si |
| **Resaltado de sintaxis** | Si | Si |
| **Deteccion de errores de sintaxis** | Si | Si |
| **Compilacion directa en VSCode** | Si | No (compilar en AppBuilder/PDSOE) |
| **Debugger integrado** | Si | No (debugger externo) |

En resumen:
- **Copilot + MCP funcionan con cualquier version** de OpenEdge (10.x, 11.x, 12.x)
- Con versiones anteriores a 12.8, puedes detectar errores de codigo en VSCode pero la compilacion final se hace en tu herramienta habitual (AppBuilder, PDSOE)
- La productividad de Copilot es la misma independientemente de la version del runtime

---

## Verificacion

Despues de configurar `settings.json`:

1. Abre un archivo `.p` en VSCode
2. Verifica que el resaltado de sintaxis esta activo (colores)
3. Si tienes OpenEdge 12.8+, intenta compilar con `Ctrl+Shift+B`
4. Revisa la barra de estado -- debe mostrar "ABL" como lenguaje detectado

---

[<-- Anterior: Estructura del Proyecto](06-Estructura-del-Proyecto)
