# tasks.json

Archivo: `.vscode/tasks.json`

Define tareas que se ejecutan directamente desde VSCode — compilar, ejecutar, matar procesos. En lugar de abrir una terminal aparte, todo se corre desde aquí.

## Tareas configuradas

### Run ABL GUI

Ejecuta `prowin.exe` (ventana gráfica de Progress) con el archivo que tengas abierto.

```json
{
    "label": "Run ABL GUI",
    "type": "process",
    "command": "C:\\Progress\\OpenEdgev128\\bin\\prowin.exe",
    "args": ["-p", "${file}", "-pf", "startup.pf"],
    "dependsOn": ["Kill AVM"],
    "problemMatcher": []
}
```

### Run ABL Batch

Igual que Run GUI pero con `_progres.exe` — sin ventana, modo batch. Para programas sin interfaz gráfica.

```json
{
    "label": "Run ABL Batch",
    "type": "process",
    "command": "C:\\Progress\\OpenEdgev128\\bin\\_progres.exe",
    "args": ["-b", "-p", "${file}", "-pf", "startup.pf"],
    "dependsOn": ["Kill AVM"],
    "problemMatcher": []
}
```

### Kill AVM

Mata el proceso de `prowin.exe` si se queda colgado.

```json
{
    "label": "Kill AVM",
    "type": "shell",
    "command": "taskkill",
    "args": ["/IM", "prowin.exe", "/F"],
    "presentation": { "reveal": "silent" },
    "problemMatcher": []
}
```

## dependsOn — Ejecución automática

Las tareas de ejecución tienen `"dependsOn": ["Kill AVM"]`. Esto le dice a VSCode: **antes de ejecutar, mata el proceso anterior**. No tienes que hacer nada extra — ya está resuelto en la configuración.

## Error 263 — Base de datos bloqueada

Como la base de datos está en modo single-user (`-1` en `startup.pf`), solo un proceso puede usarla a la vez. Si ejecutas un programa sin cerrar el anterior, obtienes **error 263** ("database is locked").

El `dependsOn` resuelve esto automáticamente, pero si ocurre:
1. Ejecutar la tarea **"Kill AVM"** manualmente
2. O cerrar cualquier ventana de Progress que esté abierta

## Cómo ejecutar una tarea

`Ctrl+Shift+P` → escribir **"Tasks: Run Task"** → seleccionar la tarea deseada.

---
< [[05 Startup PF]] | [[07 Depuracion]] >
