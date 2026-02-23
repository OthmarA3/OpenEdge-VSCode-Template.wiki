# Plan de Implementacion

## Vision general

La implementacion de Copilot + MCP en un proyecto OpenEdge se divide en **4 pasos**. El primero se cubre hoy; los pasos 2 a 4 se trabajan con el equipo de desarrollo.

```
Paso 1              Paso 2                Paso 3                 Paso 4
Entorno de    -->   Documentacion   -->   Analisis del     -->   Documentacion
Desarrollo          del Sistema           Codigo Fuente          Tecnica (MD)

[HOY]               [Con el equipo]       [Con el equipo]        [Con el equipo]
```

---

## Paso 1: Entorno de Desarrollo

> **Este paso se cubre hoy**

Instalar y configurar las herramientas necesarias:

| Herramienta | Proposito |
|---|---|
| **Visual Studio Code** | Editor principal |
| **Extension OpenEdge ABL** | Soporte de sintaxis, compilacion, IntelliSense |
| **GitHub Copilot** | Asistente de IA para generar codigo |
| **GitHub Copilot Chat** | Chat interactivo con la IA |
| **Progress MCP Connector** | Conecta Copilot con tu proyecto ABL |

Guias detalladas:
- [Instalar VSCode](04-Instalar-VSCode)
- [Extension OpenEdge ABL](05-Extension-OpenEdge-ABL)
- [Estructura del Proyecto](06-Estructura-del-Proyecto)
- [Configurar settings.json](07-Settings-JSON)

---

## Paso 2: Documentacion del Sistema

> **Se trabaja con el equipo**

Preparar la informacion que MCP necesita para entender tu sistema:

1. **Archivo .DF** con la estructura de la base de datos
   - Exportar el esquema con `prodict` o desde Data Administration
   - Colocarlo en `db/schema/`

2. **Documentacion de tablas clave**
   - Identificar las 10-20 tablas mas importantes
   - Documentar campos, tipos, relaciones e indices
   - Colocar la documentacion en `docs/`

3. **Reglas de negocio**
   - Documentar validaciones criticas
   - Convenciones de nombres del equipo
   - Patrones de codigo que se deben seguir

---

## Paso 3: Analisis del Codigo Fuente

> **Se trabaja con el equipo**

Organizar el codigo existente para que MCP lo pueda analizar:

| Tipo de archivo | Extension | Carpeta destino | Descripcion |
|---|---|---|---|
| Programas | `.p` | `src/main/p/` | Logica de negocio, reportes, procesos |
| Includes | `.i` | `src/main/i/` | Fragmentos reutilizables |
| Windows | `.w` | `src/main/w/` | Interfaces graficas (GUI) |
| Clases | `.cls` | `src/main/cls/` | Clases OOABL |
| Librerias | `.p`, `.cls` | `src/main/lib/` | Utilidades compartidas |
| Tests | `.p`, `.cls` | `src/test/` | Pruebas ABLUnit |

### Actividades del equipo:
1. Identificar los modulos principales del sistema
2. Mapear los programas a cada modulo
3. Organizar los archivos en la estructura del template
4. Verificar que todo compila correctamente

---

## Paso 4: Documentacion Tecnica (Markdown)

> **Se trabaja con el equipo**

Generar archivos Markdown que describan el codigo existente:

1. **Documentar cada modulo** en `docs/`
   - Que hace el modulo
   - Que tablas usa
   - Que programas lo componen
   - Flujo de trabajo principal

2. **Documentar CRUD de cada tabla principal**
   - Campos y tipos
   - Validaciones
   - Programas que la usan

3. **Documentar includes y librerias**
   - Para que sirve cada include
   - Parametros y variables requeridas
   - Ejemplo de uso

Esta documentacion en Markdown es la que MCP usara para darle contexto a Copilot sobre tu proyecto.

---

## Resumen

| Paso | Quien | Cuando | Resultado |
|---|---|---|---|
| 1. Entorno de Desarrollo | Hoy en taller | Hoy | VSCode + Copilot + ABL configurado |
| 2. Documentacion del Sistema | Equipo + lider tecnico | Semana 1-2 | .DF + docs de tablas clave |
| 3. Analisis del Codigo Fuente | Equipo de desarrollo | Semana 2-4 | Codigo organizado por modulo |
| 4. Documentacion Tecnica (MD) | Equipo + IA | Semana 3-5 | Markdowns por modulo y tabla |

---

[<-- Anterior: Copilot vs ChatGPT](02-Copilot-vs-ChatGPT) | [Siguiente: Instalar VSCode -->](04-Instalar-VSCode)
