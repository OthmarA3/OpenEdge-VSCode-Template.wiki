# Copilot en Acción

Con el MCP Connector instalado y configurado, Copilot deja de adivinar y empieza a conocer tu proyecto. Aquí van tres ejemplos prácticos.

## Demo 1 — Generar un FOR EACH con contexto

Abrir Copilot Chat (`Ctrl+Shift+I`) y escribir:

```
Genera un FOR EACH de la tabla Customer que muestre los datos principales del cliente
```

### Lo que genera Copilot (con MCP)

Copilot usa campos **reales** de la tabla sports2000: `CustNum`, `Name`, `Address`, `City`, `State`, `PostalCode`. No los inventa — el MCP Connector le dijo qué campos existen.

### Sin MCP vs Con MCP

| Sin MCP | Con MCP |
|---|---|
| Inventa campos genéricos: `customer_id`, `first_name` | Usa campos reales: `CustNum`, `Name`, `Address` |
| El código **no compila** | El código **compila a la primera** |

## Demo 2 — Documentar un programa existente

Abrir un programa sin comentarios (ej. `customer-report.p`) y pedirle a Copilot:

```
Documenta este programa. Agrega un encabezado con propósito, parámetros y fecha, y comentarios en las secciones clave del código
```

Copilot genera:
- Encabezado completo: propósito, tablas que usa, qué hace cada sección
- Comentarios específicos — dice "Customer" no "la tabla principal", porque el MCP le dio el contexto

> En 30 segundos documentas algo que te hubiera tomado 10 minutos.

## Demo 3 — Documentar una tabla

Pedirle a Copilot:

```
Documenta la tabla Order de sports2000. Lista todos los campos con su tipo de dato y una descripción de para qué sirve cada uno
```

Sin abrir el diccionario de datos ni buscar el `.df`, Copilot te da toda la estructura de la tabla con descripciones claras. Funciona porque el MCP Connector leyó el schema desde el `.df` que configuraste en `openedge-project.json`.

> Útil cuando llegas a un proyecto nuevo y necesitas entender las tablas rápidamente.

## Más cosas que puedes pedirle

- Refactorizar código
- Explicar lógica compleja
- Generar tests
- Crear programas desde cero basados en tus tablas reales

---
< [[09 Gitignore]] | [[11 Code Quality CABL]] >
