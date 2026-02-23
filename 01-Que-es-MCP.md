# Que es MCP (Model Context Protocol)

## Definicion

**MCP** (Model Context Protocol) es un **estandar abierto** creado por Anthropic que normaliza la forma en que los modelos de IA se conectan con herramientas, datos y APIs externas.

Piensa en MCP como un **"USB universal" para la inteligencia artificial**: un solo protocolo que permite a cualquier modelo de IA comunicarse con cualquier fuente de datos o herramienta, sin integraciones personalizadas para cada caso.

---

## Como funciona

```
                        MCP (Model Context Protocol)
                        ===========================

    +------------+          +-----------+          +------------------+
    |            |          |           |          |  Codigo fuente   |
    |  Modelo    |  <---->  |    MCP    |  <---->  |  Base de datos   |
    |  de IA     |          | Connector |          |  Documentacion   |
    |            |          |           |          |  Herramientas    |
    +------------+          +-----------+          +------------------+

    GitHub Copilot          Progress MCP           Tu proyecto ABL
                            Connector              Tablas, esquemas
                                                   Includes, patrones
```

Sin MCP, el modelo de IA solo conoce informacion generica. **Con MCP**, el modelo accede al contexto real de tu proyecto.

---

## MCP en el mundo OpenEdge / Progress

El **Progress MCP Connector** es la pieza que conecta a GitHub Copilot (dentro de VSCode) con tu entorno de desarrollo Progress:

| Lo que MCP le da a Copilot | Ejemplo |
|---|---|
| **Sintaxis ABL** | Sabe que `DEFINE VARIABLE` es valido, no inventa sintaxis |
| **Tablas y campos reales** | Conoce que la tabla `Customer` tiene el campo `Cust-Num` |
| **Esquema de la base** | Lee el archivo `.df` y entiende relaciones entre tablas |
| **Patrones del proyecto** | Detecta como organizas tus `.p`, `.i`, `.w` y `.cls` |
| **Includes existentes** | Sabe que ya tienes `{src/main/i/val-rfc.i}` y lo reutiliza |

---

## El resultado

| Sin MCP | Con MCP |
|---|---|
| La IA genera codigo ABL generico | La IA genera codigo ABL **real**, basado en tu proyecto |
| Inventa nombres de tablas y campos | Usa las tablas y campos que existen en tu base de datos |
| No conoce tus includes | Referencia los includes que ya tienes |
| Codigo que no compila | Codigo que compila y sigue los patrones de tu equipo |

**En resumen:** MCP transforma a Copilot de un asistente generico a un asistente que **conoce tu proyecto** Progress/OpenEdge.

---

**Ver tambien:** [Obtener el MCP Connector](14-Obtener-MCP-Connector) — Pasos para solicitar acceso y configurar el conector.

[Siguiente: Copilot vs ChatGPT -->](02-Copilot-vs-ChatGPT)
