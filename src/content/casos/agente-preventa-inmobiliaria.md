---
title: Agente de IA para un proyecto inmobiliario en preventa
description: Atención por WhatsApp con contexto del formulario, multimedia por tipología y derivación a asesoras.
role: automation
sector: Inmobiliaria
technologies:
  - n8n
  - Kommo
  - Google Calendar
  - Google Docs
---

## Problema

El equipo comercial necesitaba atender por WhatsApp las consultas iniciales sobre un proyecto en preventa con información consistente y aprobada, sin volver a preguntar lo que el prospecto ya había contestado en un formulario.

## Rol y responsabilidad

- Fui responsable técnico del diseño, la implementación y las pruebas del flujo en n8n y de las instrucciones de los agentes.
- Documenté las actualizaciones y sus validaciones en reportes para el cliente.

## Usuarios

- Equipo comercial y asesoras del proyecto.
- Prospectos que consultan departamentos y desean visitar el proyecto.

## Solución construida

Agente comercial capaz de:

- Procesar mensajes de texto, audio e imagen.
- Responder sobre el proyecto, las tipologías y las unidades a partir de un catálogo y una base documental aprobados.
- Compartir la imagen de la tipología consultada sin repetirla en la conversación.
- Registrar en el CRM la información comercial que el prospecto declara y actualizar etapas cuando corresponde.
- Usar el contexto del formulario en los leads provenientes de Facebook para evitar preguntas repetidas.
- Derivar a una persona cuando el prospecto pide un asesor o no existe una respuesta verificada.

## Flujo principal

1. Un prospecto escribe por WhatsApp y el mensaje llega al CRM.
2. El flujo consulta el lead y elige las instrucciones según su fuente.
3. El agente consulta el catálogo y la base documental antes de afirmar datos.
4. Cuando corresponde, envía multimedia y registra la información declarada.
5. Ante una derivación, desactiva la IA para ese lead, cambia su etapa y crea una tarea con el motivo.

## Arquitectura e integraciones

- Orquestación: n8n, con subflujos para clasificación comercial, multimedia, citas y atención humana.
- CRM y canal: Kommo y WhatsApp.
- Instrucciones del agente: Google Docs.
- Agenda: Google Calendar.

## Decisiones técnicas

- Separar las instrucciones según exista o no contexto de formulario.
- Consultar fuentes distintas para información general e inventario.
- Comunicar un resultado de agenda solo cuando la operación está confirmada.
- Antes de cambiar una etapa automáticamente, comprobar que el lead no haya pasado a atención humana.

## Límites y controles

- No realiza evaluaciones crediticias ni garantiza rentabilidad, disponibilidad, reservas o aprobaciones.
- No solicita documentos ni información financiera sensible por el chat.
- Las consultas sin información aprobada se derivan a una persona.

## Evolución de la agenda

La primera versión consultaba disponibilidad y creaba, reprogramaba y cancelaba visitas en Google Calendar. Posteriormente, a solicitud del cliente, el agente dejó de agendar y pasó a derivar las visitas a una asesora, quien confirma fecha y hora.

## Resultado

Se entregó un agente de atención comercial integrado con el CRM, con validación de la atención, la multimedia y la gestión de citas. Las métricas concretas permanecen confidenciales.
