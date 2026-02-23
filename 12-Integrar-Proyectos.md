# 12 — Integrar Proyectos Existentes

El template esta listo para proyectos nuevos, pero la realidad es que la mayoria de los equipos tienen **proyectos legacy** con codigo ABL acumulado durante anios. Esta pagina explica como migrar un proyecto existente a la estructura del template.

> Rama de ejemplo: [legacy-migration](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/example/legacy-migration)

---

## Estructura objetivo

La meta es organizar tu codigo fuente dentro de `src/main/` clasificado por tipo de archivo:

```
src/main/
  p/        Programas (.p)
  i/        Includes (.i)
  cls/      Clases (.cls)
  w/        Ventanas y formularios (.w)
  lib/      Librerias compartidas
```

Ademas:
- `docs/` — Documentacion del proyecto
- `db/data/` — Archivos de base de datos local
- `db/schema/` — Definiciones de esquema (.df)
- `db/init/` — Scripts de inicializacion de BD

---

## El problema del PROPATH en proyectos legacy

En proyectos legacy tipicos, el codigo esta distribuido en muchas carpetas sin una organizacion clara:

```
proyecto-legacy/
  modulo-ventas/
    factura.p
    factura.i
    factura-util.p
  modulo-compras/
    orden.p
    orden.i
    proveedor.cls
  comunes/
    utils.p
    constantes.i
  reportes/
    rep-ventas.p
    rep-compras.p
```

Cada carpeta tiene mezclados archivos `.p`, `.i`, `.cls`. El PROPATH termina siendo una lista interminable de carpetas:

```
modulo-ventas,modulo-compras,comunes,reportes,...
```

Agregar una carpeta nueva significa actualizar el PROPATH. Olvidarlo causa errores de "file not found" que cuestan horas.

---

## La solucion: consolidar en src/main/ con wildcard

La clave es reorganizar el codigo por **tipo de archivo** dentro de `src/main/`:

```
src/main/
  p/
    factura.p
    factura-util.p
    orden.p
    utils.p
    rep-ventas.p
    rep-compras.p
  i/
    factura.i
    orden.i
    constantes.i
  cls/
    proveedor.cls
  w/
    ...
  lib/
    ...
```

Y en el PROPATH usar un **wildcard** que cubra todas las subcarpetas:

```
src/main/*
```

Esta unica linea resuelve todo. Cualquier subcarpeta nueva dentro de `src/main/` se incluye automaticamente. No mas "me falto agregar la carpeta al PROPATH".

En `openedge-project.json`, el buildPath queda asi:

```json
"buildPath": [
  { "type": "source", "path": "src" },
  { "path": "src/main/i",   "type": "propath" },
  { "path": "src/main/p",   "type": "propath" },
  { "path": "src/main/cls", "type": "propath" },
  { "path": "src/main/w",   "type": "propath" },
  { "path": "src/main/lib", "type": "propath" }
]
```

---

## Migracion en 3 pasos

### Paso 1 — Copiar fuentes a src/main/ organizados por tipo

Toma los archivos del proyecto legacy y distribuyelos en las carpetas correspondientes:

| Extension | Carpeta destino |
|-----------|----------------|
| `.p` | `src/main/p/` |
| `.i` | `src/main/i/` |
| `.cls` | `src/main/cls/` |
| `.w` | `src/main/w/` |
| Librerias externas | `src/main/lib/` |

Si tu proyecto tiene **subcarpetas logicas** (por modulo, por funcionalidad), puedes conservarlas dentro de cada tipo:

```
src/main/p/
  ventas/
    factura.p
    nota-credito.p
  compras/
    orden.p
  reportes/
    rep-ventas.p
```

Solo asegurate de que el PROPATH incluya la carpeta raiz (`src/main/p`) y que las referencias internas usen rutas relativas correctas.

### Paso 2 — Configurar el PROPATH

Actualiza `openedge-project.json` agregando cada carpeta como `propath` en el `buildPath`. Si usas subcarpetas, agrega la carpeta raiz (ej: `src/main/p`) y OpenEdge resuelve los archivos dentro de ella.

Actualiza tambien `startup.pf` si necesitas parametros adicionales de conexion o PROPATH para ejecucion.

### Paso 3 — Compilar y verificar

1. Ejecuta "Compile All ABL" (`Ctrl+Shift+P` > "Tasks: Run Task" > "Compile All ABL")
2. Revisa el panel de Problemas (`Ctrl+Shift+M`)
3. Los errores mas comunes despues de migrar son:
   - **Include no encontrado**: Verifica que el `.i` este en `src/main/i/` y que esa carpeta este en el PROPATH
   - **Programa no encontrado**: Verifica que el `.p` llamado este en una carpeta incluida en el PROPATH
   - **Tabla no encontrada**: Verifica que la base de datos este configurada en `dbConnections` y en `startup.pf`
4. Corrige los errores y recompila hasta que todo este limpio

---

## Consejos para la migracion

- **No intentes migrar todo de golpe.** Empieza con un modulo, verifica que funcione, y luego continua con los demas.
- **Manten un backup** del proyecto original hasta que estes seguro de que todo funciona.
- **Usa git desde el inicio.** Cada paso de la migracion deberia ser un commit. Asi puedes revertir si algo sale mal.
- **Documenta las dependencias.** Si un programa depende de otro, anotalo. Esto ayuda a definir el orden de compilacion.
- **Revisa los RUN y los includes.** Son los puntos donde el PROPATH importa. Asegurate de que las rutas relativas sigan funcionando.

---

## Resumen

| Antes (legacy) | Despues (template) |
|----------------|-------------------|
| Archivos mezclados en muchas carpetas | Organizados por tipo en `src/main/` |
| PROPATH largo y fragil | PROPATH simple con pocas carpetas base |
| Agregar carpeta = actualizar PROPATH | Nuevas subcarpetas se resuelven automaticamente |
| Sin compilacion centralizada | `Compile All ABL` verifica todo el proyecto |
| Sin control de versiones | Git desde el inicio |

---

## Probar el ejemplo

La rama `example/legacy-migration` tiene un proyecto legacy ya migrado a la estructura del template. Puedes usarla para ver como queda la organizacion:

```bash
git clone https://github.com/OthmarA3/OpenEdge-VSCode-Template.git
cd OpenEdge-VSCode-Template
git checkout example/legacy-migration
code .
```

### Que observar

1. Abre `openedge-project.json` — ve como el `buildPath` tiene las carpetas de `src/main/` configuradas como `propath`
2. En el explorador lateral, observa la estructura: archivos `.p` en `src/main/p/`, archivos `.i` en `src/main/i/`
3. Compara con la carpeta `before/` que muestra como estaban los archivos **antes** de migrar (todos revueltos)

> Esta rama es un ejemplo visual del antes y despues de la migracion.

---

[<< 11 — Depuracion](11-Depuracion) | [13 — Copilot en Accion >>](13-Copilot-en-Accion)
