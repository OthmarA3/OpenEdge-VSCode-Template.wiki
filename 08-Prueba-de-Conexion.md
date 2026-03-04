# Prueba de Conexión

Archivo: `src/main/p/test-connection.p`

Antes de empezar a desarrollar, verifica que la conexión a la base de datos funciona.

## El programa

```abl
FIND FIRST Customer NO-LOCK NO-ERROR.
IF AVAILABLE Customer THEN
    MESSAGE "Conexión OK:" Customer.Name VIEW-AS ALERT-BOX.
ELSE
    MESSAGE "No se encontró la tabla Customer. Revisa tu conexión." VIEW-AS ALERT-BOX.
```

Busca el primer registro de la tabla Customer. Si lo encuentra, muestra el nombre — conexión exitosa. Si no, avisa.

## Cómo ejecutar

1. Abrir `src/main/p/test-connection.p` en VSCode
2. `Ctrl+Shift+P` → **"Tasks: Run Task"** → **"Run ABL GUI"**
3. Si aparece un alert-box con un nombre de cliente → **conexión exitosa**

## Solución de problemas

| Problema | Causa | Solución |
|---|---|---|
| Error 263 (database locked) | Otro proceso tiene la BD abierta | Ejecutar "Kill AVM" primero, o cerrar ventanas de Progress |
| No se encontró la tabla | `.df` mal referenciado | Verificar `dumpFile` en `openedge-project.json` |
| prowin.exe no encontrado | Ruta incorrecta | Verificar la ruta en `tasks.json` y `settings.json` |
| Error de conexión a BD | Ruta de BD incorrecta | Verificar `startup.pf` — la ruta debe ser relativa al proyecto |

---
< [[07 Depuracion]] | [[09 Gitignore]] >
