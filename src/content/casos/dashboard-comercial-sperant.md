---
title: Dashboard comercial integrado con Sperant
description: Proyecto en desarrollo para adaptar un dashboard comercial a un nuevo CRM inmobiliario.
role: backend
order: 5
sector: Inmobiliaria
technologies:
  - TypeScript
  - Node.js
  - Hono
  - React
  - PostgreSQL
  - Drizzle ORM
  - Vitest
---

## Problema

La inmobiliaria necesita reportes comerciales sobre Sperant. El punto de partida es una base de dashboard construida para otro CRM, cuyas métricas y reglas no pueden trasladarse sin comprobar qué representa cada dato.

## Rol y responsabilidad

- Adapto la base existente y desarrollo la integración de lectura, el modelo de datos, las vistas y las pruebas.
- Documento el traspaso, los límites de cada dato y las decisiones pendientes.

## Usuarios

- Equipo de la inmobiliaria. El alcance final está en definición.

## Construido hasta ahora

- Adaptador de solo lectura para la API de Sperant en un entorno de pruebas.
- Capturas agregadas de proformas, atenciones y unidades por proyecto, mes o estado.
- Vistas de resumen, captación y tablas sobre los datos de prueba.
- Política de retención, copias verificables y un script para crear un rol de base de datos con privilegios mínimos.

## Arquitectura y tecnologías

- API con Hono sobre Node.js y TypeScript.
- Interfaz con React y Vite.
- PostgreSQL con Drizzle ORM y migraciones versionadas.
- Pruebas con Vitest y datos inventados.

## Decisiones técnicas

- Respetar los límites de consumo de la API y simular por defecto antes de leer.
- Guardar una captura completa o no guardar nada.
- Almacenar conteos en lugar de respuestas crudas o datos personales.
- No tratar un cliente como lead ni una proforma como venta mientras no exista una definición aprobada.

## Estado del proyecto

En desarrollo. Trabaja únicamente con datos de prueba y aún no está desplegado ni representa métricas comerciales del cliente.
