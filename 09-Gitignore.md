# .gitignore

Archivo: `.gitignore` (raíz del proyecto)

El `.gitignore` le dice a Git — y por extensión a Copilot — **qué archivos ignorar**. Lo que esté aquí, Copilot no lo va a leer.

## Configuración del template

```gitignore
# Builder cache
.builder/

# Compilados
build/

# Lock files de base de datos
*.lk

# Log files
*.lg
clientlog*.log
```

## Regla de privacidad

Si tienes archivos con credenciales, configuración local con passwords, o carpetas con datos sensibles, **agrégalos al .gitignore**.

Ejemplo adicional para proyectos reales:

```gitignore
# Configuración local con credenciales
mi-config-local.pf
credenciales/

# Archivos temporales
*.bak
```

## La regla es simple

> Si es sensible, va al `.gitignore`. Si está en `.gitignore`, la IA no lo ve. Tienes **control total**.

## Archivos ya incluidos en el template

| Patrón | Qué excluye |
|---|---|
| `.builder/` | Cache interno de la extensión ABL |
| `build/` | Archivos compilados (.r) |
| `*.lk` | Lock files de la base de datos |
| `*.lg` | Log files de Progress |
| `clientlog*.log` | Logs del cliente |

---
< [[08 Prueba de Conexion]] | [[10 Copilot en Accion]] >
