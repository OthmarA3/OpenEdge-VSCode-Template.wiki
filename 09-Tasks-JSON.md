# 09 — Tasks JSON

El archivo `.vscode/tasks.json` define las **tareas automatizadas** que puedes ejecutar directamente desde VSCode. En este template hay 4 tareas preconfiguradas para ejecutar y compilar programas ABL.

> Archivo en el repositorio: [tasks.json](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/main/.vscode/tasks.json)

---

## Como ejecutar una tarea

1. Presiona `Ctrl+Shift+P` para abrir la paleta de comandos
2. Escribe **"Tasks: Run Task"**
3. Selecciona la tarea que quieras ejecutar

Tambien puedes usar `Ctrl+Shift+B` para ejecutar la tarea de compilacion por defecto (Compile ABL File).

---

## Las 4 tareas definidas

| Tarea | Ejecutable | Modo | Uso |
|-------|-----------|------|-----|
| **Run ABL GUI** | `prowin.exe` | Grafico | Ejecuta el archivo actual con interfaz grafica |
| **Run ABL Batch** | `_progres.exe -b` | Terminal | Ejecuta el archivo actual en modo batch (sin ventana) |
| **Compile ABL File** | `abl compile` | Extension | Compila el archivo actual (tarea por defecto) |
| **Compile All ABL** | `abl compile.all` | Extension | Compila todos los archivos del proyecto |

---

## JSON completo

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Run ABL GUI",
      "type": "shell",
      "command": "${config:abl.configuration.runtimes.0.path}\\bin\\prowin.exe",
      "args": [
        "-p", "${file}",
        "-pf", "${workspaceFolder}\\startup.pf"
      ],
      "group": "build",
      "presentation": {
        "reveal": "always",
        "panel": "shared"
      },
      "problemMatcher": []
    },
    {
      "label": "Run ABL Batch",
      "type": "shell",
      "command": "${config:abl.configuration.runtimes.0.path}\\bin\\_progres.exe",
      "args": [
        "-b",
        "-p", "${file}",
        "-pf", "${workspaceFolder}\\startup.pf"
      ],
      "group": "build",
      "presentation": {
        "reveal": "always",
        "panel": "shared"
      },
      "problemMatcher": []
    },
    {
      "label": "Compile ABL File",
      "type": "abl",
      "command": "compile",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": "$abl"
    },
    {
      "label": "Compile All ABL",
      "type": "abl",
      "command": "compile.all",
      "group": "build",
      "problemMatcher": "$abl"
    }
  ]
}
```

---

## Explicacion de cada tarea

### 1. Run ABL GUI

```json
{
  "label": "Run ABL GUI",
  "type": "shell",
  "command": "${config:abl.configuration.runtimes.0.path}\\bin\\prowin.exe",
  "args": [
    "-p", "${file}",
    "-pf", "${workspaceFolder}\\startup.pf"
  ]
}
```

| Elemento | Descripcion |
|----------|-------------|
| `type: "shell"` | Ejecuta un comando del sistema operativo |
| `command` | Ruta a `prowin.exe`. Usa la variable `${config:abl.configuration.runtimes.0.path}` que toma el path del runtime definido en `settings.json` |
| `-p ${file}` | Ejecuta el archivo actualmente abierto en el editor |
| `-pf startup.pf` | Carga los parametros de inicio (conexion a BD) |

**Resultado:** Abre una ventana grafica de Progress y ejecuta el programa.

### 2. Run ABL Batch

```json
{
  "label": "Run ABL Batch",
  "type": "shell",
  "command": "${config:abl.configuration.runtimes.0.path}\\bin\\_progres.exe",
  "args": [
    "-b",
    "-p", "${file}",
    "-pf", "${workspaceFolder}\\startup.pf"
  ]
}
```

| Elemento | Descripcion |
|----------|-------------|
| `command` | Ruta a `_progres.exe` — el motor ABL sin interfaz grafica |
| `-b` | Flag de modo batch. Ejecuta el programa sin abrir ninguna ventana |
| `-p ${file}` | Ejecuta el archivo actualmente abierto |
| `-pf startup.pf` | Carga los parametros de inicio |

**Resultado:** Ejecuta el programa en la terminal integrada de VSCode. Ideal para procesos que no necesitan interfaz grafica.

### 3. Compile ABL File

```json
{
  "label": "Compile ABL File",
  "type": "abl",
  "command": "compile",
  "group": {
    "kind": "build",
    "isDefault": true
  },
  "problemMatcher": "$abl"
}
```

| Elemento | Descripcion |
|----------|-------------|
| `type: "abl"` | Usa el compilador integrado de la extension ABL |
| `command: "compile"` | Compila solo el archivo actual |
| `isDefault: true` | Es la tarea de build por defecto. Se ejecuta con `Ctrl+Shift+B` |
| `problemMatcher: "$abl"` | Los errores de compilacion se muestran en el panel de Problemas de VSCode |

**Resultado:** Compila el archivo abierto y genera el `.r` en la carpeta `build/`. Los errores aparecen subrayados directamente en el editor.

### 4. Compile All ABL

```json
{
  "label": "Compile All ABL",
  "type": "abl",
  "command": "compile.all",
  "group": "build",
  "problemMatcher": "$abl"
}
```

| Elemento | Descripcion |
|----------|-------------|
| `command: "compile.all"` | Compila **todos** los archivos del proyecto (los definidos en `buildPath` con tipo `source`) |
| `problemMatcher: "$abl"` | Todos los errores se muestran en el panel de Problemas |

**Resultado:** Compilacion completa del proyecto. Util antes de hacer commit o para verificar que no hay errores en ningun archivo.

---

## Variables de VSCode utilizadas

| Variable | Valor que toma |
|----------|---------------|
| `${config:abl.configuration.runtimes.0.path}` | La ruta del runtime OpenEdge definida en `settings.json` (ej: `C:\Progress\OpenEdge`) |
| `${file}` | La ruta completa del archivo actualmente abierto en el editor |
| `${workspaceFolder}` | La ruta raiz del proyecto abierto en VSCode |

---

## Flujo tipico de trabajo

1. Abres un archivo `.p` o `.w`
2. Compilas con `Ctrl+Shift+B` (Compile ABL File)
3. Si hay errores, los corriges (aparecen en el panel de Problemas)
4. Ejecutas con `Ctrl+Shift+P` > "Tasks: Run Task" > **Run ABL GUI** o **Run ABL Batch**

---

[<< 08 — OpenEdge Project JSON](08-OpenEdge-Project-JSON) | [10 — Probar Entorno >>](10-Probar-Entorno)
