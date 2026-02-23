# Copilot vs ChatGPT: La diferencia del contexto

## El problema con IA sin contexto

Cuando le pides a **ChatGPT** (u otra IA sin conexion a tu proyecto) que genere codigo ABL, el resultado es **generico**. La IA no tiene forma de saber:

- Como se llaman tus tablas y campos
- Que includes ya existen en tu proyecto
- Que convenciones de nombres sigue tu equipo
- Cual es la estructura de tu base de datos

---

## Comparacion lado a lado

### ChatGPT (sin contexto)

```abl
/* ChatGPT inventa nombres de tablas y campos */
DEFINE TEMP-TABLE ttCliente
    FIELD iIdCliente   AS INTEGER
    FIELD cNombre      AS CHARACTER
    FIELD cDireccion   AS CHARACTER
    FIELD cTelefono    AS CHARACTER.

/* No conoce tu esquema real */
FOR EACH ttCliente NO-LOCK:
    DISPLAY ttCliente.cNombre ttCliente.cTelefono.
END.
```

Problemas:
- Inventa nombres de variables (`iIdCliente`, `cNombre`)
- No sabe que tu base de datos tiene la tabla `Customer` con campos como `Cust-Num`
- No sigue las convenciones de nombres de tu equipo
- No usa los includes que ya existen en tu proyecto
- El codigo **no compila** contra tu base de datos

---

### Copilot + MCP (con contexto)

```abl
/* Copilot conoce tu esquema real */
DEFINE VARIABLE cRFC AS CHARACTER NO-UNDO.

FIND Customer WHERE Customer.Cust-Num = 1 NO-LOCK NO-ERROR.
IF AVAILABLE Customer THEN DO:
    ASSIGN cRFC = Customer.TaxId.
    {src/main/i/val-rfc.i}
    IF VALID-RFC THEN
        MESSAGE "RFC valido para" Customer.Name VIEW-AS ALERT-BOX.
    ELSE
        MESSAGE "RFC invalido" VIEW-AS ALERT-BOX.
END.
```

Ventajas:
- Usa la tabla **real** `Customer` de tu base de datos
- Conoce el campo `Cust-Num` y otros campos reales del esquema
- **Referencia el include existente** [`val-rfc.i`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/example/crud-sports2000/src/main/i/val-rfc.i) que ya tienes en tu proyecto
- Sigue las convenciones de nombres del equipo
- El codigo **compila** porque se basa en datos reales

---

## Resumen de diferencias

| Aspecto | ChatGPT (sin contexto) | Copilot + MCP (con contexto) |
|---|---|---|
| **Nombres de variables** | Inventados | Basados en tu esquema real |
| **Tablas y campos** | Genericos | Los de tu base de datos |
| **Includes** | No los conoce | Referencia los que ya existen |
| **Convenciones del equipo** | No las sigue | Las aprende del codigo existente |
| **Compilacion** | Probablemente falla | Codigo funcional |
| **Productividad** | Debes corregir todo | Copiar, pegar y ajustar |

---

## El include val-rfc.i como ejemplo real

El archivo [`val-rfc.i`](https://github.com/OthmarA3/OpenEdge-VSCode-Template/blob/example/crud-sports2000/src/main/i/val-rfc.i) en este template es un ejemplo perfecto:

```abl
/* val-rfc.i -- Validacion basica de RFC mexicano
   Uso: {src/main/i/val-rfc.i}
   Requiere: DEFINE VARIABLE cRFC AS CHARACTER.
   Resultado: DEFINE VARIABLE VALID-RFC AS LOGICAL.
*/

DEFINE VARIABLE VALID-RFC AS LOGICAL NO-UNDO INITIAL FALSE.

IF LENGTH(cRFC) = 12 OR LENGTH(cRFC) = 13 THEN DO:
    IF cRFC MATCHES "*[A-Z][A-Z][A-Z][0-9][0-9][0-9][0-9][0-9][0-9]*"
    THEN VALID-RFC = TRUE.
END.
```

- **ChatGPT** no sabe que este include existe y escribiria la validacion desde cero
- **Copilot + MCP** detecta que ya lo tienes y lo incluye con `{src/main/i/val-rfc.i}`

---

[<-- Anterior: Que es MCP](01-Que-es-MCP) | [Siguiente: Plan de Implementacion -->](03-Plan-Implementacion)
