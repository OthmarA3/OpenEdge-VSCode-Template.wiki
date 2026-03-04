# settings.json

Archivo: `.vscode/settings.json`

Este archivo le dice a la extensión ABL **dónde está instalado Progress** en tu máquina.

## Configuración

```json
{
    "abl.configuration.runtimes": [
        {
            "name": "12.8",
            "path": "C:\\Progress\\OpenEdgev128",
            "default": true
        }
    ]
}
```

## Campos

| Campo | Descripción |
|---|---|
| `name` | Identificador del runtime (ej. "12.8") |
| `path` | Ruta de instalación de OpenEdge en tu máquina |
| `default` | `true` si este es el runtime por defecto |

## Múltiples versiones

Si tienes varias versiones de OpenEdge instaladas, puedes listar todas y elegir cuál es la default:

```json
{
    "abl.configuration.runtimes": [
        {
            "name": "12.2",
            "path": "C:\\Progress\\OpenEdge122",
            "default": false
        },
        {
            "name": "12.8",
            "path": "C:\\Progress\\OpenEdgev128",
            "default": true
        }
    ]
}
```

## Verificación

Después de clonar el repo, abrir este archivo y **verificar que la ruta corresponde a tu instalación de Progress**.

---
< [[02 Instalar MCP Connector]] | [[04 OpenEdge Project JSON]] >
