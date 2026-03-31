# 12 — Recursos y Links del Curso

Referencia rápida con todos los recursos usados durante el curso **OpenEdge ABL + IA**.

---

## Extensiones de VSCode

| Extensión | ID | Para qué sirve |
|---|---|---|
| **OpenEdge ABL** | `RiversideSoftware.openedge-abl-lsp` | Language Server, compilar, debugger |
| **GitHub Copilot** | `GitHub.copilot` | Autocompletado IA + sugerencias inline |
| **GitHub Copilot Chat** | `GitHub.copilot-chat` | Chat IA en panel lateral |
| **CABL (Code Analyzer)** | `RiversideSoftware.sonarlint-abl` | Detección de code smells en ABL |

---

## Repositorio del curso

| Recurso | Link |
|---|---|
| **Template A3** | `https://gitlab.com/a3-group/A3-OpenEdgeIA-Template` |
| `main` — proyecto base | Setup wizard, ejemplos y ejercicios CABL/Copilot |
| `exercise/copilot-actions` | 4 ejercicios Copilot con escenarios reales |
| `exercise/compile-and-debug` | Ejercicios de debugging |

---

## Documentación oficial OpenEdge

| Recurso | Link |
|---|---|
| **OpenEdge ABL Reference** | https://docs.progress.com/bundle/openedge-abl-reference |
| **Extensión ABL (Riverside)** | https://marketplace.visualstudio.com/items?itemName=RiversideSoftware.openedge-abl-lsp |
| **MCP Connector para ABL** | https://docs.progress.com/bundle/openedge-ai-coding-assistant/page/Use-the-OpenEdge-MCP-connector-for-ABL.html |
| **Solicitar acceso MCP** | https://www.progress.com/campaigns/openedge/mcp-connector-for-progress-openedge-abl |

---

## CABL — Code Analyzer for ABL

| Recurso | Link |
|---|---|
| **GitHub oficial** | https://github.com/Riverside-Software/sonar-openedge |
| **Reglas documentadas** | https://github.com/Riverside-Software/sonar-openedge/tree/master/openedge-checks/src/main/resources |
| **Marketplace VSCode** | https://marketplace.visualstudio.com/items?itemName=RiversideSoftware.sonarlint-abl |

---

## GitHub Copilot

| Recurso | Link |
|---|---|
| **Documentación oficial** | https://docs.github.com/copilot |
| **Atajos de teclado** | `Tab` acepta sugerencia · `Esc` rechaza · `Alt+]` siguiente sugerencia |
| **Copilot Chat en VSCode** | `Ctrl+Alt+I` abre el panel de chat |
| **Comandos slash** | `/explain` · `/fix` · `/tests` · `/doc` |

---

## Atajos de teclado esenciales

### Compilar y ejecutar

| Atajo | Acción |
|---|---|
| `Ctrl+F8` | Compilar archivo actual |
| `F5` | Iniciar con debugger (launch.json) |
| `Ctrl+F5` | Ejecutar sin debugger |
| `Shift+F5` | Detener ejecución |

### Debugger

| Atajo | Acción |
|---|---|
| `F9` | Toggle breakpoint |
| `F10` | Step Over (siguiente línea, no entra a sub) |
| `F11` | Step Into (entra al sub-programa) |
| `Shift+F11` | Step Out (sale del sub-programa actual) |
| `F5` | Continue (hasta el siguiente breakpoint) |

### CABL y código

| Atajo | Acción |
|---|---|
| `Ctrl+Shift+M` | Panel Problems (lista de warnings) |
| `Ctrl+Shift+X` | Panel Extensions |
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+.` | Quick Fix (bombilla en advertencias) |

---

## Archivos de configuración del proyecto

| Archivo | Ubicación | Propósito |
|---|---|---|
| `settings.json` | `.vscode/settings.json` | Config del Language Server por máquina |
| `openedge-project.json` | raíz del proyecto | Versión OE, PROPATH, DB connections |
| `tasks.json` | `.vscode/tasks.json` | Tareas: compilar, levantar DB |
| `launch.json` | `.vscode/launch.json` | Configuración del debugger |
| `openedge.ini` | raíz del proyecto | Parámetros de startup OE |
| `copilot-instructions.md` | `.github/copilot-instructions.md` | Contexto ABL para Copilot |
| `ABL_Context/` | `.github/ABL_Context/` | 84 archivos de referencia del lenguaje ABL para Copilot |

---

## Wiki del curso

| Página | Contenido |
|---|---|
| **Home** | Introducción y mapa del repositorio |
| **01** — Qué es MCP | Concepto de MCP Connector y por qué importa |
| **02** — Instalar MCP Connector | Proceso de instalación paso a paso |
| **03** — Settings JSON | Configuración del Language Server |
| **04** — OpenEdge Project JSON | Schema y opciones del proyecto |
| **05** — Startup PF | Archivo de parámetros de inicio |
| **06** — Tasks JSON | Definir tareas de compilación y DB |
| **07** — Depuración | Debugger: breakpoints, F10/F11, Call Stack |
| **08** — Prueba de Conexión | Verificar que todo funciona |
| **09** — Gitignore | Qué excluir del repositorio |
| **10** — Copilot en Acción | Prompts efectivos, ejercicios, patterns |
| **11** — Code Quality CABL | Reglas, instalación, ejemplos, quick fix |
| **12** — Recursos y Links | **Esta página** |

---

## Setup Wizard

El repositorio incluye `scripts/setup.ps1` — ejecuta este script al clonar por primera vez:

```powershell
# En terminal PowerShell, desde la raíz del proyecto:
.\scripts\setup.ps1
```

Configura automáticamente `settings.json`, `openedge-project.json` y los scripts de base de datos con los valores de tu máquina.

---

< [[11 Code Quality CABL]] | [[Home]]
