# Estructura del Proyecto

## Repositorio

Este template esta disponible en GitHub:
**[OthmarA3/OpenEdge-VSCode-Template](https://github.com/OthmarA3/OpenEdge-VSCode-Template)**

---

## Arbol completo del proyecto

```
OpenEdge-VSCode-Template/
|
|-- .vscode/                        Configuracion de VSCode
|   |-- extensions.json             Extensiones recomendadas
|   |-- launch.json                 Configuracion del debugger
|   |-- settings.json               Runtime y configuracion ABL
|   +-- tasks.json                  Tareas de compilacion y ejecucion
|
|-- db/                             Base de datos
|   |-- data/                       Archivos de datos (.db, .bi, .lg)
|   |-- schema/                     Esquema de la BD (.df)
|   +-- init/                       Scripts de inicializacion
|
|-- docs/                           Documentacion del proyecto
|   |-- tablas_clave.md             Documentacion de tablas principales
|   +-- department_crud.md          Ejemplo de documentacion CRUD
|
|-- src/                            Codigo fuente
|   |-- main/                       Codigo principal
|   |   |-- p/                      Programas (.p)
|   |   |-- i/                      Includes (.i)
|   |   |   +-- val-rfc.i           Ejemplo: validacion de RFC
|   |   |-- w/                      Windows / GUI (.w)
|   |   |   +-- department_crud.w   Ejemplo: CRUD de departamentos
|   |   |-- cls/                    Clases OOABL (.cls)
|   |   +-- lib/                    Librerias compartidas
|   +-- test/                       Pruebas ABLUnit
|
|-- openedge-project.json           Configuracion del proyecto ABL
|-- startup.pf                      Parametros de conexion a BD
|-- .gitignore                      Archivos excluidos de Git
+-- README.md                       Documentacion general
```

---

## Descripcion de cada carpeta y archivo

### `.vscode/` -- Configuracion de VSCode

Contiene los archivos de configuracion especificos de Visual Studio Code:

| Archivo | Proposito |
|---|---|
| [`extensions.json`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/main/.vscode/extensions.json) | Lista de extensiones recomendadas (ABL, Copilot, Copilot Chat) |
| [`settings.json`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/main/.vscode/settings.json) | Ruta del runtime OpenEdge y asociaciones de archivos |
| [`launch.json`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/main/.vscode/launch.json) | Configuracion del debugger (attach al AVM) |
| [`tasks.json`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/main/.vscode/tasks.json) | Tareas: Run GUI, Run Batch, Compile, Compile All |

### `db/` -- Base de datos

Organiza los archivos relacionados con la base de datos Progress:

| Subcarpeta | Contenido |
|---|---|
| `db/data/` | Archivos de la base de datos (`.db`, `.bi`, `.lg`, `.lk`) -- excluidos de Git |
| `db/schema/` | Archivos de esquema (`.df`) -- estos **si** se versionan en Git |
| `db/init/` | Scripts para crear o inicializar la base de datos |

### `docs/` -- Documentacion

Archivos Markdown que documentan el sistema. Esta documentacion es clave para que MCP le de contexto a Copilot:

- Documentacion de tablas principales
- Documentacion de modulos y CRUDs
- Reglas de negocio

### `src/main/` -- Codigo fuente principal

Tu codigo ABL organizado por tipo de archivo:

| Subcarpeta | Tipo | Descripcion |
|---|---|---|
| `src/main/p/` | `.p` | Programas: logica de negocio, reportes, procesos batch |
| `src/main/i/` | `.i` | Includes: fragmentos reutilizables de codigo |
| `src/main/w/` | `.w` | Windows: interfaces graficas (AppBuilder / GUI) |
| `src/main/cls/` | `.cls` | Clases: programacion orientada a objetos (OOABL) |
| `src/main/lib/` | `.p`, `.cls` | Librerias: utilidades y funciones compartidas |

### `src/test/` -- Pruebas

Pruebas automatizadas usando ABLUnit.

---

## Archivos de configuracion en la raiz

### `openedge-project.json`

Archivo principal de configuracion del proyecto ABL. Define:
- Nombre y version del proyecto
- Version de OpenEdge (`oeversion`)
- Rutas del PROPATH (`buildPath`)
- Directorio de compilacion (`buildDirectory`)
- Conexiones a base de datos (`dbConnections`)
- Perfiles de ejecucion (Debug, TTY)

### `startup.pf`

Archivo de parametros de inicio de Progress. Define la conexion a la base de datos:

```
# startup.pf -- Parametros de inicio de Progress
# Conexion a base de datos sports2000
-db db/data/sports2000 -1
```

---

## Carpetas auto-generadas (excluidas de Git)

Estas carpetas se generan automaticamente y estan listadas en `.gitignore`:

| Carpeta | Generada por | Contenido |
|---|---|---|
| `build/` | Compilacion ABL | Archivos `.r` compilados |
| `.builder/` | Extension ABL de VSCode | Cache interno del Language Server |
| `.pct/` | PCT / Ant builds | Archivos temporales de compilacion |

---

[<-- Anterior: Extension OpenEdge ABL](05-Extension-OpenEdge-ABL) | [Siguiente: Configurar settings.json -->](07-Settings-JSON)
