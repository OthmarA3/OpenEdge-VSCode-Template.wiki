# OpenEdge VSCode Template — Wiki

Bienvenido a la wiki del template para proyectos **Progress OpenEdge** con Visual Studio Code, GitHub Copilot y MCP Connector.

## Prerequisitos

- Progress OpenEdge 12.x (12.8 recomendado)
- Visual Studio Code (ultima version)
- Cuenta de GitHub con Copilot activo
- Windows 10/11

## Inicio rapido

```bash
# 1. Clonar el repositorio
git clone https://github.com/OthmarA3/OpenEdge-VSCode-Template.git
cd OpenEdge-VSCode-Template

# 2. Cambiar a la rama del ejercicio o ejemplo que quieras probar
git checkout exercise/compile-and-debug    # Ejercicio 1+2 (compilar y depurar)

# 3. Abrir en VSCode
code .

# 4. Compilar: Ctrl+Shift+B → Ejecutar: Ctrl+Shift+P → Tasks: Run Task → Run ABL GUI
```

> Solo necesitas ajustar la ruta de OpenEdge en `.vscode/settings.json` a tu instalacion local.

---

## Ramas disponibles

### Ramas de ejemplo

| Rama | Descripcion | Link |
|------|-------------|------|
| `main` | Template limpio | [Ver](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/main) |
| `example/hello-world` | Programa minimo | [Ver](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/example/hello-world) |
| `example/crud-sports2000` | CRUD Department | [Ver](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/example/crud-sports2000) |
| `example/legacy-migration` | Migrar proyecto legacy | [Ver](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/example/legacy-migration) |
| `example/with-copilot-docs` | Docs generados con Copilot | [Ver](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/example/with-copilot-docs) |

### Ramas de ejercicios

| Rama | Ejercicios | Archivos incluidos |
|------|------------|-------------------|
| [`exercise/compile-and-debug`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/exercise/compile-and-debug) | 1 + 2 | `ejercicio1.p`, `ejercicio2.p` |
| [`exercise/master-debug`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/exercise/master-debug) | 3 | `ej3-master.p`, `ej3-detalle.p` + `launch.json`/`tasks.json` |
| [`exercise/includes-propath`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/exercise/includes-propath) | 4 | `ej4-formato.i`, `ejercicio4.p` |
| [`exercise/copilot-actions`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/tree/exercise/copilot-actions) | 5 + 6 | `cliente-reporte.p`, prompts y ejemplo de documentacion |

> Ver la guia completa en [15 — Ejercicios Practicos](15-Ejercicios-Practicos).

## Indice

1. [Que es MCP](01-Que-es-MCP)
2. [Copilot vs ChatGPT](02-Copilot-vs-ChatGPT)
3. [Obtener MCP Connector](14-Obtener-MCP-Connector)
4. [Instalar VSCode](04-Instalar-VSCode)
5. [Extension OpenEdge ABL](05-Extension-OpenEdge-ABL)
6. [Estructura del Proyecto](06-Estructura-del-Proyecto)
7. [Settings JSON](07-Settings-JSON)
8. [OpenEdge Project JSON](08-OpenEdge-Project-JSON)
9. [Tasks JSON](09-Tasks-JSON)
10. [Probar Entorno](10-Probar-Entorno)
11. [Depuracion](11-Depuracion)
12. [Integrar Proyectos](12-Integrar-Proyectos)
13. [Copilot en Accion](13-Copilot-en-Accion)
14. [Ejercicios Practicos](15-Ejercicios-Practicos)

---

Creado por A3 Akubica — Febrero 2026
