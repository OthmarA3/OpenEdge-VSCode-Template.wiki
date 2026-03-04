# Qué es MCP

## Model Context Protocol

MCP (Model Context Protocol) es un **estándar abierto** que conecta la inteligencia artificial con tu proyecto real. No es exclusivo de Progress — lo usan muchas herramientas.

## El problema sin MCP

GitHub Copilot puede generar código, pero **no conoce tu proyecto**. No sabe qué tablas tienes, qué campos tienen esas tablas, ni conoce tus procedimientos. Cuando le pides algo, **adivina**. A veces le atina, a veces no.

Sin MCP, si le pides "genera un FOR EACH de la tabla Customer", Copilot podría inventar nombres genéricos como `customer_id`, `first_name`, `last_name` — campos que no existen en tu base de datos.

## La diferencia con MCP

Con el MCP Connector, Copilot **sabe**. El conector lee tu proyecto — tus tablas, tus campos, tus procedures — y se lo da como contexto a Copilot.

Cuando le pides "genera un FOR EACH de Customer", Copilot sabe que Customer tiene `CustNum`, `Name`, `Address`, `City`... porque el MCP Connector se lo dijo.

> **La diferencia es código correcto versus código inventado.**

## Privacidad

- El MCP Connector lee tu proyecto **localmente** — no envía nada a servidores de Progress
- Copilot **sí** trabaja en la nube de GitHub — eso es lo que lo hace inteligente
- Si tienes código sensible que no quieres que la IA vea, usa el `.gitignore` y la configuración de Copilot para excluir archivos o carpetas específicas
- Tienes **control total** de qué archivos ve la IA

## Resumen

MCP Connector es un puente entre Copilot y tu proyecto Progress. Sin el puente, Copilot adivina. Con el puente, Copilot conoce tu código.

---
< [[Home]] | [[02 Instalar MCP Connector]] >
