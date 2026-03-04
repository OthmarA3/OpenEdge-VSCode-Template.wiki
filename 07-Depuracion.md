# Depuración

Archivo: `.vscode/launch.json`

La depuración permite poner breakpoints, ver variables y ejecutar línea por línea. Si alguna vez has puesto un `MESSAGE "llegó aquí"` para encontrar un error, esto lo reemplaza.

## Configuraciones

### Debug ABL (Automatic)

La que vas a usar el **90% del tiempo**. VSCode arranca prowin con el debugger activado en el puerto 3099, se conecta automáticamente, y se detiene donde pusiste un breakpoint.

```json
{
    "name": "Debug ABL (Automatic)",
    "type": "abl",
    "request": "attach",
    "hostname": "127.0.0.1",
    "mode": "legacy",
    "port": 3099,
    "localRoot": "${workspaceFolder}",
    "pause": true,
    "preLaunchTask": "Debug: Start AVM with Debug Ready",
    "postDebugTask": "Debug: Kill AVM Process"
}
```

- `preLaunchTask` — Antes de depurar, arranca el proceso con `-debugReady 3099`
- `postDebugTask` — Al terminar, mata el proceso automáticamente

### Debug ABL (Manual)

Igual pero sin tareas automáticas. Tú arrancas prowin por tu cuenta con `-debugReady 3099` y después le dices a VSCode que se conecte. Para escenarios avanzados.

## Cómo depurar — paso a paso

1. Abrir tu archivo `.p`
2. Poner un **breakpoint**: click en el margen izquierdo (aparece un punto rojo)
3. Presionar **F5** o ir a Run → Start Debugging
4. Seleccionar **"Debug ABL (Automatic)"**

## Orden importante al conectar

Al presionar F5 pasan dos cosas casi al mismo tiempo:

1. Aparece una ventana de Progress con el mensaje: **"Use port 3099 for the Debugger to connect to"** → **NO** le des click en Aceptar todavía
2. En VSCode aparece: **"Waiting for preLaunchTask..."** con un botón **"Debug Anyway"**

**Primero** click en **"Debug Anyway"** en VSCode, **después** click en Aceptar en la alerta de Progress.

> Si lo haces al revés, VSCode no alcanza a conectarse al depurador y no funciona.

## Controles de depuración

Una vez conectado y detenido en un breakpoint:

| Tecla | Acción |
|---|---|
| **F10** (Step Over) | Avanzar una línea |
| **F11** (Step Into) | Entrar a un procedimiento |
| **F5** (Continue) | Seguir hasta el siguiente breakpoint |

A la izquierda puedes ver las **variables con sus valores en tiempo real**.

---
< [[06 Tasks JSON]] | [[08 Prueba de Conexion]] >
