# OpenEdge VSCode Template

Repositorio plantilla para desarrollar en **Progress OpenEdge ABL** usando Visual Studio Code, la extensión ABL de Riverside y GitHub Copilot con MCP Connector.

## Prerrequisitos

| Software | Versión | Notas |
|---|---|---|
| Progress OpenEdge | 12.8+ | Instalado en `C:\Progress\OpenEdgev128` (o tu ruta) |
| Visual Studio Code | Última estable | [Descargar](https://code.visualstudio.com/) |
| Extensión OpenEdge ABL | Riverside | Instalar desde el Marketplace de VSCode |
| GitHub Copilot | Activo | Requiere licencia o suscripción |
| Git | 2.x+ | [Descargar](https://git-scm.com/) |

## Clonar el repositorio

```bash
git clone https://github.com/OthmarA3/OpenEdge-VSCode-Template.git
cd OpenEdge-VSCode-Template
code .
```

## Después de clonar

1. Abrir `.vscode/settings.json` y verificar que la ruta del runtime coincide con tu instalación de OpenEdge
2. Abrir `openedge-project.json` y revisar la configuración del proyecto
3. Ejecutar `test-connection.p` para verificar la conexión a la base de datos sports2000

## Estructura del proyecto

```
OpenEdge-VSCode-Template/
├── .vscode/
│   ├── settings.json        ← Ruta del runtime de OpenEdge
│   ├── tasks.json           ← Tareas: Run GUI, Run Batch, Kill AVM
│   └── launch.json          ← Configuración de depuración
├── src/main/p/              ← Código fuente (.p)
│   ├── hello-world.p
│   ├── test-connection.p
│   ├── demo-mcp.p
│   └── customer-report.p
├── data/db/                 ← Base de datos sports2000
├── data/schema/             ← Archivo .df (schema)
├── build/                   ← Archivos compilados (.r)
├── openedge-project.json    ← Configuración del proyecto ABL
├── startup.pf               ← Parámetros de conexión a BD
└── .gitignore
```

## Navegación del wiki

Usa la barra lateral para navegar por las secciones. Cada página cubre un tema específico de la configuración y uso del entorno.

---
**Siguiente:** [[01 Que es MCP]] >
