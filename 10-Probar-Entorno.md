# 10 — Probar el Entorno

Antes de empezar a trabajar en un proyecto real, vamos a verificar que todo esta correctamente configurado con un programa de prueba minimo.

---

## Paso 1 — Crear el archivo de prueba

Crea el archivo `src/main/p/hello.p` con el siguiente contenido:

```openedge
MESSAGE "Hola desde OpenEdge en VSCode!"
    VIEW-AS ALERT-BOX.
```

> Puedes ver el archivo de ejemplo en la rama hello-world: [hello.p](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/example/hello-world/src/main/p/hello.p)

---

## Paso 2 — Compilar

1. Abre `hello.p` en el editor
2. Presiona `Ctrl+Shift+B`
3. Esto ejecuta la tarea "Compile ABL File"

**Si la compilacion es exitosa:**
- En la terminal veras un mensaje de compilacion sin errores
- Se genera el archivo `build/main/p/hello.r`
- No aparecen errores en el panel de Problemas

**Si hay errores:**
- Revisa el panel de Problemas (`Ctrl+Shift+M`)
- Los errores mas comunes son:
  - Ruta del runtime incorrecta en `settings.json`
  - PROPATH mal configurado en `openedge-project.json`
  - OpenEdge no esta instalado o la version no coincide

---

## Paso 3 — Ejecutar

Abre la paleta de comandos con `Ctrl+Shift+P`, escribe **"Tasks: Run Task"** y selecciona el modo de ejecucion:

### Opcion A: Run ABL GUI

Selecciona **"Run ABL GUI"**.

Se abre una ventana grafica de Progress con un cuadro de dialogo (ALERT-BOX) que muestra el mensaje:

```
Hola desde OpenEdge en VSCode!
```

Haz clic en **OK** para cerrar.

### Opcion B: Run ABL Batch

Selecciona **"Run ABL Batch"**.

El programa se ejecuta en la terminal integrada de VSCode. La salida se muestra directamente en la terminal.

---

## Resultados esperados

| Modo | Que pasa | Donde se ve |
|------|----------|-------------|
| **GUI** (`prowin.exe`) | Se abre una ventana grafica con un ALERT-BOX mostrando el mensaje | Ventana separada de Progress |
| **Batch** (`_progres.exe -b`) | El mensaje se imprime como texto en la terminal | Terminal integrada de VSCode |

---

## Si funciona...

Si el programa compila sin errores y puedes ejecutarlo en ambos modos, tu entorno esta **listo**. Tienes:

- La extension OpenEdge ABL funcionando
- El runtime de OpenEdge correctamente configurado
- El PROPATH resolviendo archivos
- Las tareas de compilacion y ejecucion operativas
- (Si configuraste BD) La conexion a base de datos activa

Ya puedes empezar a trabajar con tu proyecto real.

---

## Alternativa: usar la rama de ejemplo

Si prefieres no crear el archivo manualmente, puedes usar la rama `example/hello-world` que ya incluye `hello.p`:

```bash
git clone https://github.com/OthmarA3/OpenEdge-VSCode-Template.git
cd OpenEdge-VSCode-Template
git checkout example/hello-world
code .
```

En el explorador lateral de VSCode veras `src/main/p/hello.p` listo para compilar y ejecutar.

---

## Si no funciona...

### Error: "prowin.exe no encontrado"
- Verifica la ruta en `settings.json` > `abl.configuration.runtimes.0.path`
- Debe apuntar a la carpeta raiz de OpenEdge (ej: `C:\Progress\OpenEdge`)

### Error: "No compilation errors but no .r file"
- Verifica que `buildDirectory` en `openedge-project.json` este definido como `"build"`
- Verifica que la carpeta `src` este configurada como `source` en el `buildPath`

### Error: "Could not find include file"
- Verifica que las carpetas de includes esten en el `buildPath` como tipo `propath`

### Error al conectar base de datos
- Verifica que la base de datos exista en `db/data/`
- Verifica que no haya otro proceso conectado (modo `-1` es single-user)
- Revisa los parametros en `startup.pf`

---

[<< 09 — Tasks JSON](09-Tasks-JSON) | [11 — Depuracion >>](11-Depuracion)
