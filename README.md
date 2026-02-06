# Reto: Ludoteca básica (Inventario + Búsqueda + Filtros)

Este reto evalúa cómo estructuras un proyecto backend, tu lógica para resolver un problema real y tu cuidado por lo básico de seguridad.  
No buscamos perfección; buscamos claridad, consistencia y criterio.

**Stack obligatorio:** Node.js + TypeScript + PostgreSQL

---

## Objetivo

Construir una app mínima (principalmente backend) para administrar una ludoteca con:

- Inventario general
- Barra de búsqueda
- Filtros básicos
- Controles mínimos de seguridad

---

## Alcance (intencionalmente simple)

Tu solución debe permitir al menos:

- Registrar y consultar juegos/artículos del inventario
- Buscar por texto (ej. nombre, tags, etc.)
- Filtrar de forma básica (por lo que tú definas: categoría/estado/edad/jugadores/stock/etc.)
- Aplicar controles mínimos de seguridad (evitar “lo obvio”)

> Nota: No se proporciona esquema ni contrato rígido a propósito.  
> Queremos ver tu criterio para definir estructura, indexación y convenciones.

---

## Qué evaluaremos

- **Lógica:** que búsqueda y filtros sean consistentes y útiles
- **Estructura / arquitectura:** claridad para ubicar rutas, controladores, servicios, utilidades, etc.
- **Seguridad mínima:** validación de entradas, manejo de errores, secretos fuera del repo, queries parametrizadas, etc.
- **Documentación:** que podamos correr y probar sin adivinar

---

## Requisitos de entrega

Incluye en tu repositorio:

- `README.md` con:
  - cómo correr el proyecto (paso a paso)
  - variables de entorno (incluye `env.example`)
  - cómo probar (ejemplos con cURL / Postman / Swagger, lo que prefieras)
  - una breve explicación de tus decisiones (2–5 bullets)
- `env.example` (sin secretos)
- Código fuente completo
- (Opcional) `IA_NOTES.md` si usaste IA (puedes basarte en `IA_NOTES_TEMPLATE.md`)

---

## Recomendaciones (no obligatorias)

- Mantén commits claros (y PRs pequeños si trabajas con PRs)
- Usa Docker si te facilita reproducibilidad
- Prioriza lo funcional y la claridad sobre “features extra”

---

## Uso de IA

Está permitido usar IA (ChatGPT, Copilot, agentes, etc.).  
Solo pedimos transparencia: si la usaste, agrega un `IA_NOTES.md` con un resumen breve.

---

## Tiempo sugerido

Este reto está pensado para resolverse en un tiempo razonable (MVP).  
Preferimos una solución simple, estable y bien documentada, a una grande e incompleta.

---

## Entrega final

Comparte el enlace a tu repositorio (idealmente con acceso para revisión).  
Si hay instrucciones especiales (por ejemplo, credenciales locales), deben venir en el README o en el `env.example`.
