# openedge-project.json

Archivo: `openedge-project.json` (raíz del proyecto)

Este es **el archivo más importante** del proyecto. Es el corazón de la configuración. Sin este archivo, la extensión no sabe cómo compilar ni dónde están tus fuentes.

## Configuración completa

```json
{
    "name": "Ejemplo",
    "version": "1.0",
    "oeversion": "12.8",
    "graphicalMode": true,
    "charset": "utf-8",
    "buildDirectory": "build",
    "buildPath": [
        {
            "type": "source",
            "path": "src/main",
            "buildDir": "build"
        },
        {
            "path": "build",
            "type": "propath"
        }
    ],
    "dbConnections": [
        {
            "name": "sports2000",
            "dumpFile": "data/schema/sports2000.df",
            "parameterFile": "startup.pf"
        }
    ]
}
```

## Campos principales

| Campo | Descripción |
|---|---|
| `name` | Nombre descriptivo del proyecto |
| `oeversion` | Versión de OpenEdge (debe coincidir con `settings.json`) |
| `graphicalMode` | `true` para ventanas (prowin), `false` para batch (_progres) |
| `buildDirectory` | Carpeta global para archivos compilados (.r) |

## buildPath — Fuentes y dependencias

Cada entrada tiene un `type`. Hay dos tipos:

### `"type": "source"`
- Es **tu código** — lo que tú escribes
- La extensión vigila estos directorios: si modificas un `.p` o `.w`, lo detecta y recompila automáticamente
- `buildDir` indica dónde poner el `.r` resultante

### `"type": "propath"`
- Son **librerías externas** o código ya compilado que tu proyecto necesita pero que tú NO modificas
- La extensión no los monitorea ni intenta recompilarlos
- Solo los agrega al PROPATH para que Progress los encuentre en tiempo de ejecución

> **Analogía**: source es "lo que tú escribes", propath es "lo que ya está compilado y solo necesitas usar".

## Estructura recursiva

El path dice `src/main`, no una subcarpeta específica. La extensión trabaja de forma **recursiva** — escanea todo lo que haya dentro de `src/main`, incluyendo subcarpetas.

Si organizas tus fuentes así:
```
src/main/reportes/
src/main/facturas/
src/main/catalogos/
```

Los `.r` se generan con la misma estructura dentro de `build/`:
```
build/reportes/
build/facturas/
build/catalogos/
```

Define la raíz una sola vez y la extensión se encarga del resto.

## dbConnections — Conexión a base de datos

```json
"dbConnections": [
    {
        "name": "sports2000",
        "dumpFile": "data/schema/sports2000.df",
        "parameterFile": "startup.pf"
    }
]
```

| Campo | Descripción |
|---|---|
| `name` | Nombre de la base de datos |
| `dumpFile` | Ruta al archivo `.df` (schema). Lo usa la extensión para autocompletado de tablas y campos |
| `parameterFile` | Apunta al `startup.pf` con los parámetros de conexión |

> Sin este archivo, la extensión no conoce tus tablas. Y sin las tablas, ni la extensión ni el MCP Connector pueden ayudarte bien.

---
< [[03 Settings JSON]] | [[05 Startup PF]] >
