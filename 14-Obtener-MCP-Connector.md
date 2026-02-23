# Obtener el MCP Connector

## Requisitos previos

- Licencia activa de Progress OpenEdge
- Visual Studio Code instalado
- GitHub Copilot activo

---

## Paso 1 — Unirse a la comunidad Progress

Registrarse en el **Customer Validation Program** de OpenEdge en la comunidad de Progress.

**Link:** [community.progress.com — OpenEdge Customer Validation Program](https://community.progress.com/s/group/0F94Q000000HakDSAS/openedge-customer-validation-program)

1. Crear cuenta o iniciar sesion en community.progress.com
2. Buscar el grupo **OpenEdge Customer Validation Program**
3. Solicitar unirse al grupo

---

## Paso 2 — Solicitar acceso al MCP Connector

Una vez dentro de la comunidad, llenar el formulario de solicitud del conector.

**Link:** [progress.com — MCP Connector for Progress OpenEdge ABL](https://www.progress.com/campaigns/openedge/mcp-connector-for-progress-openedge-abl)

1. Completar el formulario con datos de la organizacion
2. Esperar aprobacion (normalmente en pocos dias)
3. Recibir confirmacion por correo

---

## Paso 3 — Generar un API Key

Una vez aprobado el acceso:

1. Acceder al portal de Progress con las credenciales aprobadas
2. Generar una nueva API Key para el MCP Connector
3. Copiar y guardar la clave de forma segura

---

## Paso 4 — Configurar en VS Code

### Instalar la extension `.vsix`

El MCP Connector se distribuye como archivo `.vsix`:

1. Descargar el archivo `progress-openedge-mcp-connector-abl-1.0.0.vsix`
2. En VS Code: `Ctrl+Shift+P` → **"Extensions: Install from VSIX..."**
3. Seleccionar el archivo descargado

### Configurar el API Key

Agregar en `.vscode/settings.json`:

```json
{
  "mcp-connector.apiKey": "TU_API_KEY_AQUI"
}
```

### Verificar la conexion

1. Abrir un archivo `.p` o `.w` en VS Code
2. Abrir el chat de Copilot (`Ctrl+I` o panel lateral)
3. Preguntar algo sobre tu proyecto — si responde con contexto real, esta funcionando

---

## Documentacion oficial

La guia completa de configuracion y uso esta en la documentacion oficial de Progress:

**[docs.progress.com — Use the OpenEdge MCP connector for ABL](https://docs.progress.com/bundle/openedge-ai-coding-assistant/page/Use-the-OpenEdge-MCP-connector-for-ABL.html)**

Cubre:
- Instalacion del conector
- Configuracion del API key
- Uso con GitHub Copilot Chat
- Funcionalidades disponibles
- Troubleshooting

---

## Resumen

| Paso | Accion | Link |
|------|--------|------|
| 1 | Unirse a la comunidad Progress | [OpenEdge CVP](https://community.progress.com/s/group/0F94Q000000HakDSAS/openedge-customer-validation-program) |
| 2 | Solicitar acceso al MCP Connector | [Formulario](https://www.progress.com/campaigns/openedge/mcp-connector-for-progress-openedge-abl) |
| 3 | Generar API Key | Portal de Progress |
| 4 | Configurar en VS Code | Instalar `.vsix` + API key en settings |

---

[<-- Anterior: Copilot en Accion](13-Copilot-en-Accion) | [Home](Home)
