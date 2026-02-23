# 11 — Depuracion

Una de las mayores ventajas de usar VSCode con OpenEdge es el **depurador integrado**. Ya no necesitas llenar tu codigo de `MESSAGE` para saber que esta pasando. Con breakpoints, step-by-step y paneles de variables, puedes inspeccionar tu programa en tiempo real.

---

## Parte 1 — Configuracion inicial (una sola vez)

Antes de poder depurar, necesitas habilitar el debug en tu instalacion de OpenEdge. Esto se hace **una sola vez**.

### Paso 1: Abrir ProEnv como administrador

1. Busca **ProEnv** en el menu de inicio (viene con la instalacion de OpenEdge)
2. Haz clic derecho > **Ejecutar como administrador**

### Paso 2: Habilitar el debug

En la consola de ProEnv, ejecuta:

```
proDebugEnable -enable-all
```

Este comando habilita la depuracion remota en todas las sesiones de OpenEdge. Solo necesitas hacerlo una vez por instalacion.

### Paso 3: Reiniciar el ABL Language Server

En VSCode:
1. Presiona `Ctrl+Shift+P`
2. Escribe **"ABL: Restart ABL Language Server"**
3. Seleccionalo y espera a que reinicie

Con esto, VSCode reconoce que el debug esta habilitado.

---

## Parte 2 — Depuracion en accion

### Configuracion de launch.json

El template ya incluye el archivo `.vscode/launch.json` con dos configuraciones de depuracion:

> Archivo en el repositorio: [launch.json](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/main/.vscode/launch.json)

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Attach to AVM",
      "type": "abl",
      "request": "attach",
      "hostname": "127.0.0.1",
      "mode": "legacy",
      "port": 3099,
      "localRoot": "${workspaceFolder}",
      "pause": true
    },
    {
      "name": "Attach to AVM - No GUI",
      "type": "abl",
      "request": "attach",
      "hostname": "127.0.0.1",
      "mode": "legacy",
      "port": 3099,
      "localRoot": "${workspaceFolder}",
      "pause": true
    }
  ]
}
```

| Configuracion | Cuando usarla |
|---------------|---------------|
| **Attach to AVM** | Para depurar programas ejecutados con **Run ABL GUI** (modo grafico) |
| **Attach to AVM - No GUI** | Para depurar programas ejecutados con **Run ABL Batch** (modo terminal) |

### Paso a paso para depurar

#### 1. Abre el archivo que quieres depurar

Por ejemplo, `src/main/p/hello.p` o cualquier programa `.p` / `.w`.

#### 2. Coloca breakpoints

Haz clic en el **margen izquierdo** del editor (a la izquierda de los numeros de linea). Aparece un punto rojo indicando que hay un breakpoint en esa linea.

El programa se detendra ahi cuando llegue a esa linea durante la ejecucion.

#### 3. Abre el panel de Run and Debug

Presiona `Ctrl+Shift+D` o haz clic en el icono de "play con bug" en la barra lateral izquierda.

#### 4. Selecciona el modo de depuracion

En el dropdown de la parte superior del panel, selecciona:
- **Attach to AVM** — si vas a ejecutar con Run ABL GUI
- **Attach to AVM - No GUI** — si vas a ejecutar con Run ABL Batch

#### 5. Inicia la sesion de depuracion

1. Presiona **F5** (o el boton verde de play) para iniciar el listener de debug
2. VSCode queda esperando la conexion del AVM (motor ABL)
3. Ahora ejecuta tu programa con la tarea correspondiente (`Ctrl+Shift+P` > "Tasks: Run Task" > "Run ABL GUI" o "Run ABL Batch")
4. Cuando aparezca el dialogo **"Debug Anyway"**, haz clic en el para confirmar la conexion
5. El programa se ejecuta y se detiene en el primer breakpoint

---

## Herramientas de depuracion

Una vez que el programa esta detenido en un breakpoint, tienes acceso a estas herramientas:

### Controles de ejecucion

| Tecla | Accion | Descripcion |
|-------|--------|-------------|
| **F5** | Continue | Continua la ejecucion hasta el siguiente breakpoint o hasta que termine el programa |
| **F10** | Step Over | Ejecuta la linea actual y pasa a la siguiente. Si la linea llama a un procedimiento, lo ejecuta completo sin entrar en el |
| **F11** | Step Into | Ejecuta la linea actual. Si llama a un procedimiento, entra dentro de el para depurarlo linea por linea |
| **Shift+F11** | Step Out | Sale del procedimiento actual y regresa al punto donde fue llamado |
| **Shift+F5** | Stop | Detiene la sesion de depuracion |

### Paneles de informacion

| Panel | Que muestra |
|-------|-------------|
| **Variables** | Todas las variables del scope actual con sus valores en tiempo real. Se actualizan automaticamente en cada paso |
| **Watch** | Variables o expresiones que tu agregas manualmente para monitorear. Haz clic en "+" para agregar una expresion |
| **Call Stack** | La pila de llamadas: que procedimiento llamo a cual. Puedes hacer clic en cualquier nivel para ver su contexto |
| **Breakpoints** | Lista de todos los breakpoints activos. Puedes habilitarlos/deshabilitarlos sin eliminarlos |

### Breakpoints avanzados

Ademas de los breakpoints simples (clic en el margen), puedes:
- **Clic derecho en el margen** > "Add Conditional Breakpoint" — se detiene solo si se cumple una condicion
- **Clic derecho en un breakpoint** > "Edit Breakpoint" — agrega una condicion o contador

---

## Depurar desde el programa principal (Master)

Cuando tu aplicacion tiene un programa principal que llama a otros con `RUN`, no necesitas depurar archivo por archivo. Puedes depurar **toda la cadena** desde el punto de entrada.

### El concepto

En lugar de ejecutar `${file}` (el archivo abierto), creas una tarea que siempre ejecuta tu programa principal. Cualquier breakpoint en archivos llamados via `RUN` o `{include}` sera alcanzado durante la ejecucion.

### Paso 1: Agregar tarea para el programa master

En `.vscode/tasks.json`, agrega estas dos tareas:

```json
{
  "label": "Run Master",
  "type": "shell",
  "command": "${config:abl.configuration.runtimes.0.path}\\bin\\_progres.exe",
  "args": [
    "-b",
    "-p", "src/main/p/master.p",
    "-pf", "${workspaceFolder}\\startup.pf",
    "-debugReady", "3099"
  ],
  "presentation": {
    "reveal": "always",
    "panel": "shared"
  },
  "problemMatcher": []
},
{
  "label": "Kill AVM",
  "type": "shell",
  "command": "taskkill",
  "args": ["/IM", "_progres.exe", "/F"],
  "presentation": {
    "reveal": "silent"
  },
  "problemMatcher": []
}
```

| Tarea | Proposito |
|-------|-----------|
| **Run Master** | Ejecuta tu programa principal con `-debugReady 3099` para que conecte al debugger |
| **Kill AVM** | Mata el proceso `_progres.exe` al terminar — evita procesos colgados |

> **Nota:** Cambia `src/main/p/master.p` por la ruta real de tu programa principal. Si es GUI, usa `prowin.exe` en lugar de `_progres.exe` y quita `-b`.

### Paso 2: Agregar perfil de depuracion con limpieza automatica

En `.vscode/launch.json`, agrega esta configuracion:

```json
{
  "name": "Debug Master",
  "type": "abl",
  "request": "attach",
  "hostname": "127.0.0.1",
  "mode": "legacy",
  "port": 3099,
  "localRoot": "${workspaceFolder}",
  "pause": true,
  "postDebugTask": "Kill AVM"
}
```

La clave es `postDebugTask`: cuando terminas la sesion de debug, VSCode ejecuta automaticamente la tarea "Kill AVM" para limpiar el proceso.

### Paso 3: Flujo de depuracion

1. **Abre cualquier archivo** donde quieras poner breakpoints (el master, un include, un sub-programa)
2. **Coloca breakpoints** en las lineas que te interesen
3. Selecciona **"Debug Master"** en el panel Run and Debug
4. Presiona **F5** — VSCode empieza a escuchar en puerto 3099
5. Ejecuta la tarea: `Ctrl+Shift+P` > "Tasks: Run Task" > **"Run Master"**
6. El programa conecta al debugger (gracias a `-debugReady 3099`)
7. **Cualquier breakpoint se activa** — sin importar en que archivo este
8. Al terminar (Shift+F5), `postDebugTask` mata el proceso automaticamente

### El parametro `-debugReady`

```
-debugReady <puerto>
```

Este parametro le dice al motor ABL (AVM) que se conecte al debugger en el puerto especificado. Es lo que permite que VSCode intercepte la ejecucion.

- Sin `-debugReady`: el programa se ejecuta normalmente, sin debug
- Con `-debugReady 3099`: el programa busca un debugger en puerto 3099 al iniciar

### Ventajas de este enfoque

- **Un solo punto de entrada** — siempre depuras desde el master
- **Breakpoints en cualquier archivo** — master, includes, sub-programas llamados con RUN
- **Limpieza automatica** — no se quedan procesos colgados despues de depurar
- **Call Stack completo** — ves la cadena de llamadas: master > sub-programa > include

---

## Ya no necesitas MESSAGE para depurar

Antes:
```openedge
/* Depuracion a la antigua */
MESSAGE "Llego aqui" VIEW-AS ALERT-BOX.
MESSAGE "Valor de x:" x VIEW-AS ALERT-BOX.
MESSAGE "Entro al IF" VIEW-AS ALERT-BOX.
```

Ahora:
- Pones un breakpoint
- Ves todas las variables en el panel
- Avanzas paso a paso
- Sin modificar el codigo
- Sin recompilar

---

[<< 10 — Probar Entorno](10-Probar-Entorno) | [12 — Integrar Proyectos >>](12-Integrar-Proyectos)
