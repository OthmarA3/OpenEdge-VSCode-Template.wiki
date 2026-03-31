# Code Quality con CABL

**CABL** (Code Analyzer for ABL) es una extensión de VSCode que analiza tu código ABL en tiempo real — sin ejecutarlo — y detecta problemas conocidos como `FOR EACH` sin `NO-LOCK`, variables sin usar, o bloques `CATCH` vacíos.

---

## Instalación

1. Abrir VSCode
2. `Ctrl+Shift+X` → Extensions
3. Buscar `RiversideSoftware.sonarlint-abl`
4. Click **Install**
5. **Reload Window** cuando VSCode lo solicite (`Ctrl+Shift+P` → Reload Window)

No requiere licencia ni servidor. El modo standalone incluye todas las reglas.

---

## Verificación

Después de instalar:

1. Abrir cualquier archivo `.p`
2. Escribir `FOR EACH Customer:` (sin `NO-LOCK`)
3. Debe aparecer un **subrayado amarillo** casi al instante
4. Hover sobre el subrayado → descripción del problema y nombre de la regla

Si no aparece el warning: Reload Window y verificar que el archivo es `.p` o `.cls`.

---

## Reglas principales

| ID de regla | Problema detectado | Riesgo si se ignora |
|---|---|---|
| `oe.db.table.nolock` | `FOR EACH` sin `NO-LOCK` | Share locks → timeouts con múltiples usuarios |
| `oe.db.find.noerror` | `FIND` sin `NO-ERROR` | Error en runtime si el registro no existe |
| `oe.lang.unused.variable` | Variable definida pero nunca usada | Código muerto, confusión al mantener |
| `oe.lang.empty.catch` | Bloque `CATCH` vacío | Errores silenciados → imposible diagnosticar |
| `oe.lang.dead.code` | Código después de un `RETURN` | Nunca se ejecuta, confunde al lector |
| `oe.lang.proc.length` | Procedimiento con más de 200 líneas | Hace demasiado → debe dividirse |

Lista completa: [Riverside-Software/sonar-openedge en GitHub](https://github.com/Riverside-Software/sonar-openedge)

---

## Ejemplos de código

### FOR EACH sin NO-LOCK

```abl
/* CABL: warning oe.db.table.nolock */
FOR EACH Customer:
    DISPLAY Customer.Name.
END.
```

**Correcto:**

```abl
FOR EACH Customer NO-LOCK:
    DISPLAY Customer.Name.
END.
```

---

### FIND sin NO-ERROR

```abl
/* CABL: warning oe.db.find.noerror */
FIND Customer WHERE Customer.CustNum = 1.
DISPLAY Customer.Name.
```

**Correcto:**

```abl
FIND Customer WHERE Customer.CustNum = 1 NO-ERROR.
IF AVAILABLE Customer THEN
    DISPLAY Customer.Name.
```

---

### Variable sin usar

```abl
/* CABL: warning oe.lang.unused.variable */
DEFINE VARIABLE cUnused AS CHARACTER NO-UNDO.
```

**Correcto:** Eliminar la variable o usarla.

---

### CATCH vacío

```abl
/* CABL: warning oe.lang.empty.catch */
DO ON ERROR UNDO, LEAVE:
    RUN algoProcedure.p.
    CATCH e AS Progress.Lang.Error:
        /* nada aquí */
    END CATCH.
END.
```

**Correcto:**

```abl
DO ON ERROR UNDO, LEAVE:
    RUN algoProcedure.p.
    CATCH e AS Progress.Lang.Error:
        MESSAGE "Error en algoProcedure: " + e:GetMessage(1) VIEW-AS ALERT-BOX.
    END CATCH.
END.
```

---

## Quick Fix

Para algunas reglas, CABL ofrece corrección automática:

1. Hacer click en la línea con warning
2. Aparece una **bombilla** en el margen izquierdo
3. Click en la bombilla → seleccionar la corrección propuesta

Disponible principalmente para `NO-LOCK` y `NO-ERROR`.

---

## Panel Problems

`Ctrl+Shift+M` abre el panel de problemas con la lista completa de warnings del archivo activo. Click en cualquier entrada lleva directo a la línea del problema.

Útil para revisar un archivo completo antes de hacer commit.

---

## Archivos de práctica

El repositorio incluye cinco archivos en `src/main/exercises/` con code smells intencionales para practicar con CABL:

| Archivo | Regla que activa |
|---|---|
| `CABL-variable-sin-uso.p` | Variable declarada que nunca se usa |
| `CABL-consulta-bd-sin-uso-index.p` | Consulta sin aprovechamiento de índice (WholeIndex) |
| `CABL-backslash-en-string.p` | Backslash en string — comportamiento diferente en UNIX |
| `CABL-can-do-en-where.p` | CAN-DO en WHERE — filtro ejecutado en el cliente |
| `CABL-transaccion-amplia.p` | Transacción que abarca todo el procedimiento |

Abrir cualquiera de estos archivos con CABL instalado y verificar que aparecen los warnings. `Ctrl+Shift+M` muestra la lista completa en el panel Problems.

---

< [[10 Copilot en Accion]] | [[12 Recursos y Links]] >
