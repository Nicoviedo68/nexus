# Arquitectura de Nexus

**Código fuente privado · Showcase.** Este documento no incluye el grafo de n8n, credenciales, rutas de servidor ni datos de clientes. Describe el flujo que Cortech publica en el portafolio y en la demo [cortechcol.com/nexus](https://cortechcol.com/nexus/).

## Qué hace el agente

Nexus es un agente de atención al cliente. En un chat entiende texto, fotos, notas de voz, videos y PDF, recomienda un servicio, guarda el lead en PostgreSQL y agenda una cita con anticipo simulado.

El portafolio lo resume así: hecho con n8n y OpenAI.

## Diagrama

```mermaid
flowchart TD
  U["Persona"] --> CH["Chat web en cortechcol.com/nexus"]
  CH --> NG["nginx"]
  NG --> FL["Flujo n8n"]
  FL --> TX["Conversación: GPT-4.1 mini"]
  FL --> AU["Audio: Whisper / gpt-4o-mini-transcribe"]
  FL --> VI["Video: Gemini"]
  FL --> DOC["PDF o archivo de texto: el agente lo lee"]
  FL --> DB["PostgreSQL: leads"]
  FL --> OUT["Respuesta en texto o en voz, con transcripción"]
  FL --> CIT["Cita: Google Meet, 30 min, hora de Bogotá"]
  CIT --> PAY["Anticipo simulado, sin cobro real"]
  FL --> HUM["Paso a una persona por WhatsApp"]
```

Las cajas salen de la página de la demo («Hecho con» y los estados del chat) y de la ficha del portafolio. No afirman el orden interno de los nodos de n8n.

## Canal

Hay un canal de entrada publicado: el chat web.

- Se escribe un mensaje o se graba una nota de voz.
- Se adjunta, se arrastra o se pega un archivo.
- La indicación visible admite imágenes, audio y video de hasta 20 MB, y PDF.
- Si el formato no corresponde, el chat pide imagen, audio, video, PDF o texto.
- El idioma del chat es español o inglés.
- La respuesta puede pedirse en texto o en voz. En voz, el chat habla y deja la transcripción. Si no puede generar el audio, deja el texto.

WhatsApp no es un canal de entrada de esta demo. Es la vía para seguir con una persona, y también uno de los servicios que el asistente explica.

## Qué hace cada pieza publicada

| Pieza | Qué se ve en la demo o en el portafolio |
| --- | --- |
| nginx | Está en el stack de la demo. El chat se sirve en cortechcol.com/nexus. |
| n8n | El portafolio presenta el agente como hecho con n8n y OpenAI. |
| GPT-4.1 mini | Modelo de conversación listado en la demo. Con una foto, el chat muestra «Analizando tu imagen…». |
| Whisper / gpt-4o-mini-transcribe | Audio. El chat muestra «Transcribiendo tu audio…» y puede mostrar la transcripción de la nota. |
| Gemini | Video. El chat muestra «Viendo tu video…». |
| PostgreSQL | El portafolio dice que los leads se guardan ahí. |
| Voz de la respuesta | El chat genera la voz de la respuesta y, si falla, conserva el texto. La demo no publica el nombre de ese modelo. |
| PDF y texto | El chat avisa «Leyendo tu documento…» o «Leyendo tu archivo…». No hay un lector nombrado aparte del agente. |

## Cita y anticipo

Cuando la demo confirma una cita, muestra:

- videollamada de 30 minutos por Google Meet
- código, servicio, fecha y hora en hora de Bogotá (UTC−5)
- nombre y contacto, si ya los tiene
- enlace para pagar el anticipo
- opción de agregar la cita al calendario

El anticipo es el 30 %. La página de pago dice que es una demostración: no procesa un pago real y no pide datos de tarjeta. Al simular el pago, avisa que el cupo quedó reservado para la videollamada.

En el chat, el pie lo dice en una línea: precios referenciales y pagos simulados.

## Paso a una persona

El chat ofrece hablar con un humano. El mensaje que arma va por WhatsApp, a nombre de Nicolás, de Cortech, y lleva un resumen del caso (cita, servicio de interés o la consulta, según lo que haya en la conversación).

## Catálogo que explica

Desde el chat se puede pedir más detalle de estos servicios. Los valores son los de la demo, marcados como referenciales:

| Servicio | Referencia |
| --- | --- |
| Agente de IA WhatsApp y redes | desde USD 450 |
| Automatizaciones con n8n | desde USD 300 |
| CRM con IA | desde USD 900 |
| Agente de voz con IA | desde USD 600 |
| Web / landing con chat IA | desde USD 400 |
| Diagnóstico de 30 min | Gratis |

## Qué queda fuera de este documento

- El código del flujo y de la interfaz.
- Credenciales, tokens, direcciones IP y rutas de servidor.
- Nombres o logos de clientes.
- Métricas de atención que el sitio no publica.

## Dónde probarlo

- Demo: [https://cortechcol.com/nexus/](https://cortechcol.com/nexus/)
- Video de 1:20 en el portafolio: [nexus.mp4](https://cortechcol.com/_assets/videos/nexus.mp4)
- Sitio: [https://cortechcol.com](https://cortechcol.com)
