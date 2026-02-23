# 15 — Ejercicios Practicos

Ejercicios para probar por tu cuenta cada concepto clave: compilacion, ejecucion, depuracion, includes, PROPATH y Copilot con MCP.

> **Prerequisito:** Haber completado la configuracion del entorno (slides 10-21) y tener el proyecto template abierto en VSCode.

---

## Ramas de ejercicios — Listos para usar

Cada ejercicio tiene una **rama dedicada** con los archivos ya creados. Solo clona la rama y prueba:

```bash
# Clonar el repo template
git clone https://github.com/OthmarA3/OpenEdge-VSCode-Template.git
cd OpenEdge-VSCode-Template

# Cambiar a la rama del ejercicio que quieras probar
git checkout exercise/compile-and-debug    # Ejercicios 1 y 2
git checkout exercise/master-debug         # Ejercicio 3
git checkout exercise/includes-propath     # Ejercicio 4
git checkout exercise/copilot-actions      # Ejercicios 5 y 6
```

| Rama | Ejercicios | Archivos incluidos |
|------|------------|-------------------|
| [`exercise/compile-and-debug`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/exercise/compile-and-debug) | 1 + 2 | `ejercicio1.p`, `ejercicio2.p` |
| [`exercise/master-debug`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/exercise/master-debug) | 3 | `ej3-master.p`, `ej3-detalle.p` + `launch.json`/`tasks.json` actualizados |
| [`exercise/includes-propath`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/exercise/includes-propath) | 4 | `ej4-formato.i`, `ejercicio4.p` |
| [`exercise/copilot-actions`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/exercise/copilot-actions) | 5 + 6 | `cliente-reporte.p`, prompts y ejemplo de documentacion |

> **Tip:** Con la rama, no necesitas crear archivos manualmente — solo abrir VSCode y seguir los pasos.

### Abrir en VSCode

Despues de hacer `git checkout`, abre el proyecto en VSCode:

```bash
code .
```

En el **explorador lateral** (Ctrl+Shift+E), verifica que la carpeta `src/main/p/` contiene los archivos del ejercicio. Si los ves, estas listo para empezar.

> **Alternativa:** Si prefieres escribir el codigo tu mismo, quedate en la rama `main` (template limpio) y sigue las instrucciones de "Crear el archivo" en cada ejercicio.

---

## Ejercicio 1: Compilar y Ejecutar

📂 **Rama:** `git checkout exercise/compile-and-debug`

**Concepto:** Verificar que el entorno funciona — compilar y ejecutar un programa ABL.

> **Objetivo:** Confirmar que el entorno compila y ejecuta correctamente.
>
> **Resultado esperado:** El archivo `build/main/p/ejercicio1.r` se genera sin errores. En modo GUI aparece una ventana con "Hola Odesa!". En modo Batch se imprime el texto en la terminal de VSCode.

### Crear el archivo (o usar el de la rama)

Crea `src/main/p/ejercicio1.p`:

```openedge
/* ejercicio1.p — Hola desde VSCode */
DEFINE VARIABLE cNombre AS CHARACTER NO-UNDO
    INITIAL "Odesa".

MESSAGE "Hola " + cNombre + "!"
    VIEW-AS ALERT-BOX INFORMATION.
```

### Compilar

1. Con el archivo abierto, presiona **Ctrl+Shift+B** (Compile ABL File)
2. Si no hay errores, el compilado se genera en `build/`
3. Si hay error, revisa la pestaña **Problems** (Ctrl+Shift+M)

### Ejecutar en modo GUI

1. Presiona `Ctrl+Shift+P`
2. Escribe **"Tasks: Run Task"**
3. Selecciona **"Run ABL GUI"**
4. Debe aparecer una ventana con el mensaje "Hola Odesa!"

### Ejecutar en modo Batch

1. `Ctrl+Shift+P` > "Tasks: Run Task" > **"Run ABL Batch"**
2. La salida aparece en la **terminal** de VSCode (no hay ventana)

### Que observar

| Modo | Ejecutable | Resultado |
|------|-----------|-----------|
| **GUI** | `prowin.exe` | Ventana con alert box |
| **Batch** | `_progres.exe -b` | Texto en terminal |

> **Tip:** Si el programa no compila, verifica la ruta de OpenEdge en `settings.json` > `abl.configuration.runtimes`.

---

## Ejercicio 2: Depuracion — Archivo Individual

📂 **Rama:** `git checkout exercise/compile-and-debug`

**Concepto:** Depurar un programa paso a paso. Ver variables cambiar en tiempo real.

> **Objetivo:** Usar el depurador para inspeccionar variables sin modificar codigo.
>
> **Resultado esperado:** El breakpoint se activa dentro del `FOR EACH`. En el panel Variables ves `dTotal`, `iCuenta` y `Customer` cambiando en cada iteracion. F10 avanza linea por linea.

### Crear el archivo (o usar el de la rama)

Crea `src/main/p/ejercicio2.p`:

```openedge
/* ejercicio2.p — Recorrer clientes */
DEFINE VARIABLE dTotal AS DECIMAL NO-UNDO.
DEFINE VARIABLE iCuenta AS INTEGER NO-UNDO.

FOR EACH Customer NO-LOCK
    WHERE Customer.Cust-Num <= 10:
    dTotal = dTotal + Customer.Balance.
    iCuenta = iCuenta + 1.
END.

MESSAGE "Total:" dTotal "Clientes:" iCuenta
    VIEW-AS ALERT-BOX.
```

### Preparar la depuracion

1. Abre `ejercicio2.p` en VSCode
2. Haz clic en el **margen izquierdo** de la linea `dTotal = dTotal + ...` — aparece un punto rojo (breakpoint)
3. Abre el panel **Run and Debug** con `Ctrl+Shift+D`
4. En el dropdown superior, selecciona **"Attach to AVM"**

### Iniciar la depuracion

1. Presiona **F5** — VSCode empieza a escuchar en puerto 3099
2. Ejecuta la tarea: `Ctrl+Shift+P` > "Tasks: Run Task" > **"Run ABL GUI"**
3. Aparece dialogo — click en **"Debug Anyway"**
4. El programa se detiene en tu breakpoint

### Explorar las herramientas

En cada iteracion del `FOR EACH`:

| Panel | Que ves |
|-------|---------|
| **Variables** | `dTotal` y `iCuenta` cambian en cada paso |
| **Variables > Customer** | `Name`, `Balance`, `Cust-Num` del registro actual |
| **Watch** | Agrega `dTotal > 5000` para ver cuando se cumple |

### Controles

| Tecla | Accion |
|-------|--------|
| **F10** | Step Over — avanza una linea |
| **F5** | Continue — salta al siguiente breakpoint |
| **F11** | Step Into — entra dentro de una llamada |
| **Shift+F5** | Stop — termina la sesion |

> **Diferencia clave vs MESSAGE:** Con el depurador ves **todas** las variables al mismo tiempo, sin modificar el codigo y sin recompilar.

---

## Ejercicio 3: Depuracion — Master vs Archivo Abierto

📂 **Rama:** `git checkout exercise/master-debug` — incluye `launch.json` y `tasks.json` con perfil "Debug Master" y tarea "Kill AVM"

**Concepto:** Entender la diferencia entre depurar un archivo abierto y depurar desde el programa principal.

> **Objetivo:** Entender por que depurar desde el master es mas poderoso que depurar un archivo individual.
>
> **Resultado esperado:**
> - **Prueba A:** El breakpoint se activa solo en `ej3-detalle.p`. Call Stack muestra un solo nivel.
> - **Prueba B:** Los breakpoints se activan en ambos archivos. Call Stack muestra la cadena `ej3-master.p` → `ej3-detalle.p`. Aparecen 3 MESSAGEs en orden: "Inicio master", nombres de clientes, "Fin master".

### Crear 2 archivos (o usar los de la rama)

**`src/main/p/ej3-master.p`** (programa principal):

```openedge
/* ej3-master.p — Programa principal */
MESSAGE "Inicio master" VIEW-AS ALERT-BOX.
RUN src/main/p/ej3-detalle.p.
MESSAGE "Fin master" VIEW-AS ALERT-BOX.
```

**`src/main/p/ej3-detalle.p`** (sub-programa):

```openedge
/* ej3-detalle.p — Sub-programa llamado desde master */
FOR EACH Customer NO-LOCK
    WHERE Customer.Cust-Num <= 5:
    MESSAGE Customer.Name VIEW-AS ALERT-BOX.
END.
```

### Prueba A: Depurar archivo abierto

1. Abre `ej3-detalle.p`
2. Pon breakpoint en `MESSAGE Customer.Name`
3. F5 > Run ABL GUI (ejecuta `ej3-detalle.p`)
4. **Resultado:** El breakpoint se activa — pero estas depurando **solo** el sub-programa, sin el contexto del master

### Prueba B: Depurar desde el master

1. Abre **ambos archivos** en VSCode
2. Pon breakpoints en:
   - `ej3-master.p` linea del `MESSAGE "Inicio master"`
   - `ej3-master.p` linea del `RUN`
   - `ej3-detalle.p` linea del `MESSAGE Customer.Name`
3. Abre `ej3-master.p` (debe ser el archivo activo)
4. F5 > Run ABL GUI (ejecuta `ej3-master.p`)
5. **Resultado:** Se detiene en **todos** los breakpoints — el master Y el sub-programa

### Que observar en la Prueba B

- **Call Stack** muestra la cadena: `ej3-detalle.p` fue llamado desde `ej3-master.p`
- Puedes hacer clic en cualquier nivel del Call Stack para ver las variables de ese contexto
- Al poner breakpoint en el sub-programa, se activa **solo cuando es llamado desde el master**

### La diferencia

| Metodo | Que depuras | Call Stack |
|--------|------------|------------|
| **Archivo abierto** | Solo ese archivo | Solo muestra el archivo |
| **Desde el master** | Toda la cadena de ejecucion | Master > sub-programa > includes |

> **Tip:** Para programas grandes, siempre depura desde el master. Asi ves el flujo completo de tu aplicacion.

---

## Ejercicio 4: Includes y PROPATH

📂 **Rama:** `git checkout exercise/includes-propath`

**Concepto:** Crear un include, usarlo en un programa, y verificar que el PROPATH resuelve la referencia.

> **Objetivo:** Verificar que includes se resuelven via PROPATH y depurar dentro de ellos con F11.
>
> **Resultado esperado:** `ejercicio4.p` compila sin error (el include se resuelve). Al ejecutar, los nombres de los clientes aparecen en Title Case. Al depurar con F11 (Step Into), VSCode entra dentro del archivo `.i` y puedes recorrerlo linea por linea.

### Crear el include (o usar el de la rama)

Crea `src/main/i/ej4-formato.i`:

```openedge
/* ej4-formato.i — Include: formatear nombre a Title Case */
DEFINE VARIABLE cFormato AS CHARACTER NO-UNDO.
cFormato = CAPS(SUBSTRING(cNombre, 1, 1))
         + LC(SUBSTRING(cNombre, 2)).
```

### Crear el programa

Crea `src/main/p/ejercicio4.p`:

```openedge
/* ejercicio4.p — Usar un include */
DEFINE VARIABLE cNombre AS CHARACTER NO-UNDO.

FOR EACH Customer NO-LOCK
    WHERE Customer.Cust-Num <= 5:
    cNombre = Customer.Name.
    {src/main/i/ej4-formato.i}
    MESSAGE cFormato VIEW-AS ALERT-BOX.
END.
```

### Compilar

1. **Ctrl+Shift+B** para compilar `ejercicio4.p`
2. Si compila correctamente, el PROPATH esta bien configurado
3. Si da error `Could not find include file`: verificar `openedge-project.json`

### Verificar PROPATH

En `openedge-project.json`, la seccion `buildPath` debe incluir:

```json
{
  "path": "src/main/i",
  "type": "propath"
}
```

Esto le dice al compilador donde buscar los archivos `.i`.

### Depurar con F11 (Step Into)

1. Breakpoint en la linea `{src/main/i/ej4-formato.i}` del programa
2. F5 > Run ABL GUI
3. Cuando llegue al breakpoint, presiona **F11** (Step Into)
4. **VSCode entra dentro del include** y puedes depurar linea por linea

| Tecla | En un include |
|-------|---------------|
| **F10** (Step Over) | Ejecuta todo el include como una sola linea |
| **F11** (Step Into) | Entra dentro del include, linea por linea |

> **Concepto clave:** El PROPATH en `openedge-project.json` es equivalente al PROPATH que configuras en la sesion de Progress. Sin el, el compilador no encuentra tus includes.

---

## Ejercicio 5: Copilot — Generar Codigo con Contexto

📂 **Rama:** `git checkout exercise/copilot-actions` — incluye `prompts-copilot.md` con los prompts listos y `cliente-reporte.p` para refactorizar

**Concepto:** Copilot + MCP genera codigo que conoce tus tablas y tu proyecto. No es codigo generico.

> **Objetivo:** Comprobar que Copilot + MCP genera codigo con tablas y campos reales, no generico.
>
> **Resultado esperado:**
> - **Prompt 1:** Genera un `FOR EACH Customer` con campos reales (`Name`, `City`, `Balance`), no tablas inventadas.
> - **Prompt 2:** Genera un `.i` que usa `LENGTH()` para validar el RFC.
> - **Prompt 3:** Separa la logica en un include (`src/main/i/`) y el programa principal lo referencia con `{src/main/i/nombre.i}`.

### Abrir Copilot Chat

Presiona `Ctrl+Shift+I` o haz clic en el icono de Copilot en la barra lateral.

### Prompt 1: Generar un programa

Escribe en el chat:

> "Genera un programa ABL que liste los clientes con balance mayor a 1000, mostrando nombre, ciudad y balance"

**Que observar:**
- Copilot usa la tabla `Customer` real (no inventada)
- Usa campos reales: `Name`, `City`, `Balance`
- La sintaxis ABL es correcta (`FOR EACH`, `NO-LOCK`, `WHERE`)

### Prompt 2: Generar un include

> "Crea un include para validar que un RFC tenga 13 caracteres. La variable de entrada se llama cRFC"

**Que observar:**
- Genera un `.i` con la sintaxis correcta
- Usa `LENGTH()` y manejo de errores ABL
- Sigue las convenciones del proyecto

### Prompt 3: Refactorizar codigo existente

1. Abre uno de los programas anteriores (ej: `ejercicio2.p`)
2. Pide:

> "Refactoriza este programa: separa la logica de negocio en un include y el programa principal solo lo llama"

**Que observar:**
- Copilot entiende la estructura del proyecto (`src/main/i/` para includes)
- Genera el include Y modifica el programa principal
- Mantiene la referencia `{src/main/i/nombre.i}` correcta

### Comparacion: Copilot vs ChatGPT

| Aspecto | Copilot + MCP | ChatGPT |
|---------|--------------|---------|
| Tablas | Usa `Customer`, `Order` reales | Inventa `tblClientes` |
| Campos | `Cust-Num`, `Name`, `Balance` | Inventa `id_cliente` |
| Sintaxis | ABL correcto | Mezcla con otros lenguajes |
| Estructura | Respeta `src/main/` | Generica |
| Includes | Sabe que tienes `{src/main/i/...}` | No conoce tu proyecto |

---

## Ejercicio 6: Copilot — Documentar Codigo Existente

📂 **Rama:** `git checkout exercise/copilot-actions` — incluye `ejemplo-documentacion.md` con el formato esperado

**Concepto:** Usar Copilot para generar documentacion tecnica de programas y tablas de la BD.

> **Objetivo:** Generar documentacion tecnica automatica y entender el ciclo docs ↔ IA.
>
> **Resultado esperado:** Copilot genera un Markdown con descripcion, tablas usadas, flujo de ejecucion y parametros. El archivo se guarda en `docs/`. Al tener mas documentacion en `docs/`, las sugerencias de Copilot mejoran porque tiene mas contexto.

### Documentar un programa

1. Abre cualquier `.p` del proyecto (ej: `ejercicio2.p`)
2. En Copilot Chat, escribe:

> "Documenta este programa en Markdown: que hace, que tablas usa, parametros y flujo principal"

3. Copilot genera un Markdown con:
   - Descripcion del proposito
   - Tablas y campos utilizados
   - Flujo de ejecucion paso a paso
   - Variables y su proposito
4. Guarda el resultado en `docs/main/p/ejercicio2.md`

### Documentar tablas de la BD

1. Si tienes el archivo `.df`, abrelo en VSCode
2. En Copilot Chat:

> "Genera documentacion de las tablas Customer y Order: campos, tipos de datos, indices y relaciones"

3. Guarda en `docs/tablas/customer.md` y `docs/tablas/order.md`

### Estructura de documentacion sugerida

```
docs/
├── main/
│   ├── p/              # Documentacion de programas
│   │   ├── ejercicio1.md
│   │   └── ejercicio2.md
│   └── i/              # Documentacion de includes
│       └── ej4-formato.md
└── tablas/             # Documentacion de BD
    ├── customer.md
    └── order.md
```

### El ciclo de retroalimentacion

```
Tu codigo  ──>  Copilot genera docs  ──>  Docs en docs/
     ^                                         |
     └── Copilot usa docs como contexto ──────┘
```

Mientras mas documentacion generes, **mejor entiende Copilot tu sistema** y mejores sugerencias te da. Es un ciclo virtuoso.

---

## Resumen de ejercicios

| # | Ejercicio | Concepto clave |
|---|-----------|---------------|
| 1 | Compilar y ejecutar | `tasks.json`, GUI vs Batch |
| 2 | Depuracion basica | Breakpoints, variables, Step Over |
| 3 | Master vs archivo | Depurar toda la cadena, Call Stack |
| 4 | Includes y PROPATH | `openedge-project.json`, Step Into |
| 5 | Copilot genera codigo | MCP Connector = contexto real |
| 6 | Copilot documenta | Retroalimentacion docs ↔ IA |

---

[<< 14 — Obtener MCP Connector](14-Obtener-MCP-Connector) | [Home](Home)
