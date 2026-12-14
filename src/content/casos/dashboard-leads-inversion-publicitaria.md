---
title: Dashboard de leads e inversión con Kommo y Meta Ads
description: Reportes comerciales que reúnen el embudo del CRM y la inversión en Meta Ads.
role: backend
sector: Inmobiliaria
technologies:
  - TypeScript
  - Node.js
  - Hono
  - React
  - PostgreSQL
  - Drizzle ORM
  - Better Auth
  - Docker
---

## Problema

El cliente necesitaba saber en qué etapa del embudo estaban sus leads, de qué anuncios y audiencias provenían y cuánto se invertía para conseguirlos, con datos repartidos entre su CRM y Meta.

## Rol y responsabilidad

- Desarrollé el backend, la sincronización de datos, el dashboard y las pruebas.
- Migré la persistencia a PostgreSQL y preparé el despliegue a producción.

## Usuarios

- Equipo comercial y de marketing del cliente.
- Administradores que gestionan accesos y sincronizaciones.

## Solución construida

Dashboard autenticado con:

- Cohortes por etapa actual y actividad por fecha de evento.
- Comparación entre períodos y embudo acumulado.
- Matrices por anuncio y audiencia, y reporte por formulario de captación.
- Inversión, resultados y costo por lead de Meta.
- Sincronización bajo demanda y programada de forma opcional.

## Arquitectura e integraciones

- API con Hono sobre Node.js y TypeScript estricto.
- Interfaz con React y Vite.
- PostgreSQL privado con Drizzle ORM y migraciones versionadas.
- Kommo mediante OAuth y Meta Marketing API, ambos en modo de solo lectura.
- Sesiones y usuarios con Better Auth, sin registro público.
- Despliegue en contenedor con Dokploy.

## Decisiones técnicas

- Mantener separadas las métricas de Kommo y Meta, sin mezclarlas como numerador y denominador.
- Mostrar como no disponible un dato ausente, en lugar de reemplazarlo por cero.
- Conservar la última sincronización válida cuando una fuente falla.
- Cifrar en la base de datos las credenciales de la conexión con el CRM.
- Explicar en cada reporte la fuente, la base de fechas y las limitaciones del cálculo.

## Resultado

El dashboard se desplegó en producción y reúne en un solo lugar el seguimiento comercial y la inversión publicitaria. Las métricas concretas permanecen confidenciales.
