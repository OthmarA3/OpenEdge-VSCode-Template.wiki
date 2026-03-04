# Instalar MCP Connector

El proceso tiene 7 pasos. Los pasos 1-4 requieren autorización de Progress (puede tardar hasta 24 horas). Los pasos 5-7 se completan de inmediato.

---

## Paso 1 — Registro en Progress Community

1. Ir a [community.progress.com](https://community.progress.com)
2. Si ya tienes cuenta, iniciar sesión. Si no, crear una (es gratis)
3. Usar tu correo corporativo
4. Llenar los datos: nombre, empresa, país
5. Si pide verificar correo, revisar la bandeja de entrada (y spam)

## Paso 2 — Confirmar cuenta

1. Revisar el correo de confirmación de Progress
2. Si incluye código de activación, ingresarlo en el portal
3. Guardar en favoritos la documentación oficial:
   [docs.progress.com — MCP Connector](https://docs.progress.com/bundle/openedge-ai-coding-assistant/page/Use-the-OpenEdge-MCP-connector-for-ABL.html)

## Paso 3 — Solicitar acceso a Progress Data Cloud

1. Ir al formulario de solicitud:
   [progress.com — MCP Connector for OpenEdge ABL](https://www.progress.com/campaigns/openedge/mcp-connector-for-progress-openedge-abl)
2. Llenar el formulario con tus datos
3. Enviar la solicitud
4. **Esperar** — Progress puede tardar hasta 24 horas en autorizar el acceso

## Paso 4 — Unirse al Customer Validation Program

1. Ir a [OpenEdge Customer Validation Program](https://community.progress.com/s/group/0F94Q000000HakDSAS/openedge-customer-validation-program)
2. Click en **"Ask to Join"** (esquina superior izquierda)
3. Llenar el formulario
4. Esperar autorización por correo

> En este punto tienes dos cosas pendientes: acceso a Progress Data Cloud y membresía al programa de validación. Cuando ambas estén listas, continúas.

## Paso 5 — Obtener la API key

Una vez autorizado:

1. Ir a [Progress Data Cloud](https://openedge.data.progress.cloud/spa/login)
2. En el dashboard, buscar **"OpenEdge MCP"** en la lista
3. Click en el ícono de configuración (esquina superior derecha) → **Services**
4. Click en el ícono de perfil (esquina superior derecha) → click en tu correo
5. Click en **"Manage your API Key"**
6. Generar una nueva API key
7. **Copiar y guardar** la API key en un lugar seguro

## Paso 6 — Descargar e instalar la extensión .vsix

La extensión no está en el Marketplace de VSCode. Se descarga desde el Customer Validation Program.

1. Ir a la página del [Customer Validation Program](https://community.progress.com/s/group/0F94Q000000HakDSAS/openedge-customer-validation-program)
2. Descargar el archivo `progress-openedge-mcp-connector-abl-1.0.0.vsix`
3. En VSCode: `Ctrl+Shift+P` → **"Extensions: Install from VSIX..."**
4. Seleccionar el archivo `.vsix` descargado
5. **NO cerrar VSCode** — `Ctrl+Shift+P` → **"Developer: Reload Window"**
6. Verificar que aparece un botón naranja/amarillo en la barra de estado (abajo a la derecha)

## Paso 7 — Configurar la API key

1. Click en el botón del MCP Connector en la barra de estado
2. Pegar tu API key
3. El botón debería cambiar a verde o mostrar indicador de conexión

> Cuando generes tu propia API key, vuelves a este botón para actualizarla.

---
< [[01 Que es MCP]] | [[03 Settings JSON]] >
