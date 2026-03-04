# startup.pf

Archivo: `startup.pf` (raíz del proyecto)

Archivo de parámetros de Progress que define cómo conectarse a la base de datos.

## Contenido

```
-db data/db/sports2000 -1
```

## Parámetros

| Parámetro | Descripción |
|---|---|
| `-db data/db/sports2000` | Ruta a la base de datos (relativa al proyecto) |
| `-1` | Modo single-user (un solo proceso a la vez) |

## Ruta relativa

La ruta es **relativa al proyecto**, no absoluta. Esto significa que funciona igual en cualquier máquina — no importa dónde clonaste el repo.

## Modo single-user (-1)

El parámetro `-1` es importante: significa que solo **un proceso** puede usar la base de datos a la vez. Si ejecutas un programa y no lo cierras, el siguiente falla con **error 263** ("database is locked").

Las tareas en `tasks.json` ya incluyen `dependsOn: ["Kill AVM"]` para matar el proceso anterior automáticamente antes de cada ejecución.

## Parámetros adicionales

Si necesitas conexión remota u otros parámetros, agrégalos aquí:

```
-db data/db/sports2000 -1
-H servidor.ejemplo.com
-S 5555
```

---
< [[04 OpenEdge Project JSON]] | [[06 Tasks JSON]] >
