---
title: Extensión de CRM para Chatwoot
description: Embudos, leads y automatizaciones integrados en Chatwoot sin modificar su núcleo.
role: backend
order: 1
sector: Distribución comercial
technologies:
  - TypeScript
  - Node.js
  - Fastify
  - React
  - PostgreSQL
  - Docker
  - Playwright
---

## Problema

El equipo atendía conversaciones en Chatwoot y necesitaba gestionar sus leads desde la misma herramienta, sin mantener una versión modificada de la plataforma.

## Rol y responsabilidad

- Desarrollé la extensión: interfaz, API, procesos en segundo plano, integración con Chatwoot y pruebas.
- Documenté la instalación, la actualización y la reversión.

## Qué añade sobre Chatwoot

- Embudos y etapas configurables, con tablero Kanban y vista de lista.
- Leads vinculados a contactos y conversaciones, con responsable, equipo, historial y motivos de pérdida.
- Actividades y tareas pendientes, filtros y acciones masivas.
- Panel del lead dentro de la conversación.
- Automatizaciones con disparadores, condiciones y acciones, con registro de cada ejecución y reintentos.
- Notificaciones y actualización del tablero en tiempo real.
- Permisos según el rol y la visibilidad de cada agente.
- Conector opcional para vincular canales de WhatsApp mediante QR.

## Arquitectura e integraciones

- API con Fastify sobre Node.js y TypeScript.
- Worker independiente para las automatizaciones.
- Interfaz con React, integrada en el panel de Chatwoot y en sus conversaciones.
- PostgreSQL, con notificaciones internas para los eventos en tiempo real.
- Webhooks firmados desde Chatwoot.
- Despliegue en contenedor con Docker.

## Decisiones técnicas

- Mantener la extensión independiente del núcleo de Chatwoot.
- Reutilizar la sesión de Chatwoot para autenticar y limitar el acceso a cada cuenta.
- Ejecutar las automatizaciones fuera de las peticiones de la interfaz.
- Evitar leads duplicados al crearlos de forma automática.
- Probar la integración con una instancia real de Chatwoot en un entorno aislado.

## Resultado

La extensión se desplegó y añade gestión comercial a la herramienta de conversaciones. Su generalización para otros clientes sigue en curso.
