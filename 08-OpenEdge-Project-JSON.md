# 08 — OpenEdge Project JSON

El archivo `openedge-project.json` es el **corazon de la configuracion** del proyecto OpenEdge en VSCode. Es leido por la extension ABL para saber como compilar, donde buscar archivos, que base de datos conectar y que perfil usar.

> Archivo en el repositorio: [openedge-project.json](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/main/openedge-project.json)

---

## JSON completo del template

```json
{
  "name": "MiProyecto",
  "version": "1.0",
  "oeversion": "12.8",
  "graphicalMode": true,
  "charset": "utf-8",
  "includeFileExtensions": [
    ".i",
    ".f"
  ],
  "buildPath": [
    {
      "type": "source",
      "path": "src"
    },
    {
      "path": "src/main/i",
      "type": "propath"
    },
    {
      "path": "src/main/p",
      "type": "propath"
    },
    {
      "path": "src/main/lib",
      "type": "propath"
    }
  ],
  "buildDirectory": "build",
  "dbConnections": [
    {
      "name": "sports2000",
      "connect": "-db db/data/sports2000 -1",
      "schemaFile": "db/schema/sports2000.df",
      "aliases": [
        "sports2000"
      ]
    }
  ],
  "numThreads": 1,
  "procedures": [],
  "compilationOptions": {
    "-cpstream": "utf-8",
    "-cpinternal": "utf-8",
    "-cpcase": "utf-8"
  },
  "profiles": [
    {
      "name": "Debug",
      "inherits": "default",
      "value": {
        "graphicalMode": true
      }
    },
    {
      "name": "TTY",
      "value": {
        "graphicalMode": false
      }
    }
  ]
}
```

---

## Explicacion seccion por seccion

### Identificacion del proyecto

| Propiedad | Valor | Descripcion |
|-----------|-------|-------------|
| `name` | `"MiProyecto"` | Nombre del proyecto. Cambialo al nombre de tu aplicacion |
| `version` | `"1.0"` | Version del proyecto |
| `oeversion` | `"12.8"` | Version de OpenEdge instalada. Debe coincidir con tu instalacion |
| `graphicalMode` | `true` | `true` = modo GUI (prowin), `false` = modo batch (\_progres) |
| `charset` | `"utf-8"` | Codificacion de caracteres del proyecto |

### includeFileExtensions

```json
"includeFileExtensions": [".i", ".f"]
```

Define que extensiones adicionales se consideran parte del proyecto. Los `.i` son includes y los `.f` son archivos de formularios. Los `.p`, `.w` y `.cls` ya se incluyen por defecto.

### buildPath — Donde buscar archivos

El `buildPath` define dos tipos de entradas:

| Tipo | Funcion | Ejemplo |
|------|---------|---------|
| `source` | Carpeta raiz del codigo fuente. La extension compila desde aqui | `"path": "src"` |
| `propath` | Carpetas que se agregan al PROPATH. OpenEdge las usa para resolver includes y llamadas a programas | `"path": "src/main/i"` |

En el template, la configuracion es:

```json
"buildPath": [
  { "type": "source", "path": "src" },
  { "path": "src/main/i",   "type": "propath" },
  { "path": "src/main/p",   "type": "propath" },
  { "path": "src/main/lib", "type": "propath" }
]
```

- **`src`** (source): La extension busca archivos `.p`, `.w`, `.cls` para compilar dentro de `src/` y sus subcarpetas
- **`src/main/i`** (propath): Los archivos `.i` (includes) estan aqui
- **`src/main/p`** (propath): Los programas `.p` se resuelven desde aqui
- **`src/main/lib`** (propath): Librerias compartidas

### buildDirectory

```json
"buildDirectory": "build"
```

Carpeta donde se generan los archivos compilados (`.r`). Se crea automaticamente al compilar. Esta carpeta esta en el `.gitignore`.

### dbConnections — Conexion a base de datos

```json
"dbConnections": [
  {
    "name": "sports2000",
    "connect": "-db db/data/sports2000 -1",
    "schemaFile": "db/schema/sports2000.df",
    "aliases": ["sports2000"]
  }
]
```

| Propiedad | Descripcion |
|-----------|-------------|
| `name` | Nombre logico de la base de datos |
| `connect` | Parametros de conexion. `-db db/data/sports2000` apunta a la BD local. `-1` indica modo single-user |
| `schemaFile` | Ruta al archivo `.df` con la definicion del esquema. La extension lo usa para autocompletado de tablas y campos |
| `aliases` | Aliases para referirse a la base de datos en el codigo |

> **Nota:** La conexion `-1` (single-user) es ideal para desarrollo local. Para conectar a un servidor, usarias `-H hostname -S puerto -N TCP`.

### compilationOptions — Opciones de compilacion

```json
"compilationOptions": {
  "-cpstream": "utf-8",
  "-cpinternal": "utf-8",
  "-cpcase": "utf-8"
}
```

| Opcion | Descripcion |
|--------|-------------|
| `-cpstream` | Code page para archivos de entrada/salida (streams) |
| `-cpinternal` | Code page interna del motor ABL |
| `-cpcase` | Code page para comparaciones case-insensitive |

Todas en `utf-8` aseguran soporte correcto para caracteres especiales (acentos, enie, etc.).

### profiles — Perfiles de ejecucion

```json
"profiles": [
  {
    "name": "Debug",
    "inherits": "default",
    "value": {
      "graphicalMode": true
    }
  },
  {
    "name": "TTY",
    "value": {
      "graphicalMode": false
    }
  }
]
```

| Perfil | Hereda de | graphicalMode | Uso |
|--------|-----------|---------------|-----|
| **Debug** | `default` | `true` | Para depuracion con GUI. Hereda toda la configuracion base y solo fuerza modo grafico |
| **TTY** | _(ninguno)_ | `false` | Para ejecucion batch/terminal. Ideal para procesos sin interfaz grafica |

El perfil activo se selecciona desde la barra de estado de VSCode (esquina inferior).

---

## startup.pf — Parametros de inicio

El archivo `startup.pf` complementa la configuracion del proyecto. Se usa cuando ejecutas programas desde las tareas de VSCode.

```
# startup.pf — Parametros de inicio de Progress
# Conexion a base de datos sports2000
-db db/data/sports2000 -1
```

| Parametro | Descripcion |
|-----------|-------------|
| `-db db/data/sports2000` | Conecta la base de datos sports2000 ubicada en `db/data/` |
| `-1` | Modo single-user (un solo proceso accede a la BD) |

Este archivo se referencia en las tareas (`tasks.json`) con el parametro `-pf startup.pf`. Asi, cada vez que ejecutas un programa desde VSCode, se conecta automaticamente a la base de datos de prueba.

> Para agregar mas parametros de inicio (PROPATH adicional, otras bases de datos, opciones de memoria), simplemente agrega lineas al archivo `startup.pf`.

---

## Ejemplo con sports2000

La rama `example/crud-sports2000` tiene una version mas completa del `openedge-project.json` con la base de datos sports2000 ya configurada:

> [Ver openedge-project.json en crud-sports2000](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/example/crud-sports2000/openedge-project.json)

---

## Resumen

El `openedge-project.json` le dice a la extension ABL:
- **Que compilar** (source path)
- **Donde buscar dependencias** (propath)
- **Donde guardar compilados** (buildDirectory)
- **Que base de datos usar** (dbConnections)
- **Con que opciones compilar** (compilationOptions)
- **Que perfiles tener disponibles** (profiles)

Y el `startup.pf` asegura que al **ejecutar** un programa, la base de datos de prueba se conecte automaticamente.

---

[<< 07 — Settings JSON](07-Settings-JSON) | [09 — Tasks JSON >>](09-Tasks-JSON)
