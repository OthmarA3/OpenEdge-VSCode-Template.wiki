# 13 — Copilot en Accion

GitHub Copilot no es solo para autocompletar lineas. Con **Copilot Chat**, puedes pedirle que genere programas completos, documentacion y analisis de tu base de datos, todo desde VSCode y en lenguaje natural.

Aqui mostramos tres casos de uso reales con ABL y la base de datos sports2000.

> Ramas de ejemplo:
> - [crud-sports2000](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/example/crud-sports2000) — CRUD generado
> - [with-copilot-docs](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/example/with-copilot-docs) — Documentacion generada

---

## Caso 1 — Generar un CRUD completo

### El prompt

Abre Copilot Chat (`Ctrl+Shift+I` o clic en el icono de Copilot) y escribe:

> "Crear un programa tipo CRUD para la tabla Department de la base de datos sports2000"

### El resultado

Copilot genera un archivo `.w` completo con:

- **Formulario** con los campos de la tabla Department
- **Browse** (grilla) para visualizar los registros existentes
- **Operaciones CRUD**: Create, Read, Update, Delete
- **Manejo de errores** con bloques DO ... ON ERROR
- **Navegacion** entre registros
- **Transacciones** correctamente delimitadas

El archivo generado se guarda en `src/main/w/department_crud.w`.

### Que revisar

Copilot genera codigo funcional, pero siempre revisa:
- Que los nombres de tablas y campos coincidan con tu esquema
- Que las transacciones esten correctamente delimitadas
- Que el manejo de errores sea adecuado para tu caso
- Que los tipos de datos de los campos sean correctos

> Es un punto de partida excelente. Te ahorra el 80% del trabajo repetitivo y tu te enfocas en el 20% que requiere logica de negocio.

---

## Caso 2 — Generar documentacion de un programa

### El prompt

Con el archivo `department_crud.w` abierto en el editor, escribe en Copilot Chat:

> "Crear archivo de documentacion del programa department_crud.w"

### El resultado

Copilot genera un archivo Markdown (`docs/department_crud.md`) con:

- **Descripcion general** del programa
- **Parametros** de entrada y salida
- **Flujo del programa** paso a paso
- **Funciones y procedimientos internos** documentados
- **Tablas y campos utilizados**
- **Notas tecnicas** relevantes

### Por que es util

- Los proyectos ABL legacy rara vez tienen documentacion
- Generar documentacion de un programa existente toma segundos, no horas
- Puedes generar docs de todo tu proyecto y tener una base de conocimiento navegable
- Nuevos miembros del equipo entienden el codigo mucho mas rapido

---

## Caso 3 — Generar documentacion de la base de datos

### El prompt

En Copilot Chat, escribe:

> "Generar documentacion de las tablas clave dentro del sistema"

Si tienes el archivo de esquema (`db/schema/sports2000.df`) o la base de datos conectada, Copilot puede analizar la estructura y generar documentacion.

### El resultado

Copilot genera un archivo `docs/tablas_clave.md` con:

- **Listado de tablas principales** y su proposito
- **Campos de cada tabla** con tipo de dato y descripcion
- **Relaciones entre tablas** (claves foraneas, referencias logicas)
- **Indices** definidos y su proposito (performance, unicidad)
- **Diagrama conceptual** de las relaciones

### Ejemplo de estructura generada

```markdown
## Tabla: Department
- DeptCode (CHARACTER) — Codigo del departamento (PK)
- DeptName (CHARACTER) — Nombre del departamento
- ...

### Indices
- idx-deptcode (UNIQUE, PRIMARY) — DeptCode

### Relaciones
- Employee.DeptCode -> Department.DeptCode
```

### Por que es util

- Entender la estructura de una base de datos legacy es una de las tareas mas costosas
- Con la documentacion generada, cualquier desarrollador puede navegar las tablas sin abrir el Data Dictionary
- Es un excelente punto de partida que puedes refinar con conocimiento del negocio

---

## Consejos para usar Copilot con ABL

### Haz prompts especificos

| Prompt vago | Prompt efectivo |
|-------------|----------------|
| "Haz un programa" | "Crear un programa CRUD para la tabla Department de sports2000 con browse, formulario y manejo de errores" |
| "Documenta esto" | "Crear documentacion Markdown del programa department_crud.w, incluyendo descripcion, flujo, funciones internas y tablas usadas" |
| "Explica la BD" | "Generar documentacion de las tablas Department, Employee y Customer de sports2000, incluyendo campos, indices y relaciones" |

### Usa el contexto

- **Abre los archivos relevantes** antes de preguntar. Copilot usa los archivos abiertos como contexto
- **Menciona nombres concretos**: tablas, campos, programas
- **Si tienes el .df**, abrelo para que Copilot conozca el esquema

### Itera

Copilot no genera codigo perfecto a la primera. Pero genera una base solida. El flujo ideal es:

1. **Pide** a Copilot que genere
2. **Revisa** el resultado
3. **Refina** con mas instrucciones ("Agrega validacion de campos obligatorios", "Cambia el browse para mostrar tambien el nombre del departamento")
4. **Compila** y prueba

---

## Resumen

| Caso de uso | Que genero Copilot | Tiempo ahorrado |
|-------------|-------------------|-----------------|
| CRUD Department | Programa .w completo con formulario, browse, CRUD y errores | Horas de trabajo manual |
| Documentacion de programa | Markdown con descripcion, flujo, funciones, tablas | Trabajo que usualmente no se hace |
| Documentacion de BD | Markdown con tablas, campos, relaciones, indices | Dias de analisis manual |

La combinacion de **VSCode + Extension ABL + Copilot** convierte lo que antes era desarrollo tedioso en un flujo productivo donde te enfocas en la logica de negocio.

---

## Probar los ejemplos

Puedes ver el resultado de Copilot en las ramas de ejemplo, sin necesidad de tener Copilot configurado:

### CRUD sports2000

```bash
git clone https://github.com/OthmarA3/OpenEdge-VSCode-Template.git
cd OpenEdge-VSCode-Template
git checkout example/crud-sports2000
code .
```

- Abre `src/main/w/department_crud.w` — es el CRUD completo generado por Copilot
- Revisa `src/main/i/val-rfc.i` — include de validacion
- Ejecuta con `Tasks: Run Task` → **Run ABL GUI** para ver la aplicacion en funcionamiento

### Documentacion generada con Copilot

```bash
git checkout example/with-copilot-docs
```

- Abre la carpeta `docs/` — contiene `department_crud.md` y `tablas_clave.md`
- Son ejemplos de la documentacion que Copilot genera a partir de tus programas y tu esquema de BD
- Estos archivos sirven como contexto adicional para que Copilot genere mejores sugerencias

---

[<< 12 — Integrar Proyectos](12-Integrar-Proyectos) | [Inicio >>](Home)
