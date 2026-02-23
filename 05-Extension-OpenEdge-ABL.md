# Extension OpenEdge ABL (Riverside Software)

## Que es esta extension

La extension **OpenEdge ABL** de Riverside Software es la herramienta oficial para trabajar con codigo Progress/OpenEdge dentro de Visual Studio Code. Proporciona:

- **Resaltado de sintaxis** para archivos `.p`, `.i`, `.w` y `.cls`
- **IntelliSense** (autocompletado) para palabras clave ABL
- **Compilacion automatica** al guardar
- **Integracion con el debugger** de Progress
- **Navegacion de codigo** (ir a definicion, encontrar referencias)
- **Deteccion de errores** en tiempo real

---

## Instalar la extension OpenEdge ABL

1. Abre VSCode
2. Abre el panel de **Extensiones** con `Ctrl+Shift+X`
3. En el buscador, escribe: `OpenEdge ABL`
4. Busca la extension de **Riverside Software** (verificar el editor)
5. Haz clic en **Install**
6. Espera a que termine la instalacion

Enlace directo en el Marketplace:
[OpenEdge ABL - VS Marketplace](https://marketplace.visualstudio.com/items?itemName=RiversideSoftware.openedge-abl-lsp)

---

## Instalar extensiones de GitHub Copilot

Ademas de la extension de ABL, necesitas instalar dos extensiones de Copilot:

### GitHub Copilot
1. En el panel de Extensiones (`Ctrl+Shift+X`)
2. Busca: `GitHub Copilot`
3. Instala la extension de **GitHub**
4. Enlace: [GitHub Copilot - VS Marketplace](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)

### GitHub Copilot Chat
1. En el panel de Extensiones (`Ctrl+Shift+X`)
2. Busca: `GitHub Copilot Chat`
3. Instala la extension de **GitHub**
4. Enlace: [GitHub Copilot Chat - VS Marketplace](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat)

---

## Extensiones recomendadas del proyecto

Este template incluye un archivo [`extensions.json`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/main/.vscode/extensions.json) que define las extensiones recomendadas:

```json
{
  "recommendations": [
    "RiversideSoftware.openedge-abl-lsp",
    "GitHub.copilot",
    "GitHub.copilot-chat"
  ]
}
```

Cuando abras este proyecto en VSCode, aparecera automaticamente una notificacion para instalar las extensiones recomendadas. Solo haz clic en **Install All**.

---

## Verificacion

Despues de instalar las tres extensiones, verifica lo siguiente:

| Extension | Verificacion |
|---|---|
| **OpenEdge ABL** | Abre un archivo `.p` — debe tener resaltado de sintaxis en colores |
| **GitHub Copilot** | El icono de Copilot aparece en la barra de estado (abajo) |
| **GitHub Copilot Chat** | Puedes abrir el panel de chat con `Ctrl+Shift+I` o desde la barra lateral |

---

[<-- Anterior: Instalar VSCode](04-Instalar-VSCode) | [Siguiente: Estructura del Proyecto -->](06-Estructura-del-Proyecto)
