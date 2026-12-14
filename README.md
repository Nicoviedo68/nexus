<p align="center">
  <img src="assets/banner.svg" alt="Nexus · Asistente de IA multimodal" width="100%">
</p>

<p align="center">
  <a href="https://cortechcol.com/nexus/"><img alt="Demo en vivo" src="https://img.shields.io/badge/demo-En%20vivo-a78bfa?style=for-the-badge&amp;labelColor=040814"></a>
  <img alt="En producción" src="https://img.shields.io/badge/estado-En%20producci%C3%B3n-22d3ee?style=for-the-badge&amp;labelColor=040814">
</p>

<p align="center">
  <img alt="n8n" src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&amp;logo=n8n&amp;logoColor=white">
  <img alt="OpenAI GPT-4.1 mini" src="https://img.shields.io/badge/GPT--4.1%20mini-412991?style=flat-square&amp;logo=openai&amp;logoColor=white">
  <img alt="Whisper" src="https://img.shields.io/badge/Whisper%20%2F%20gpt--4o--mini--transcribe-22d3ee?style=flat-square&amp;labelColor=040814">
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini%20(video)-a78bfa?style=flat-square&amp;labelColor=040814">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white">
  <img alt="nginx" src="https://img.shields.io/badge/nginx-009639?style=flat-square&amp;logo=nginx&amp;logoColor=white">
</p>

<p align="center">
  <img src="assets/nexus-icon.png" alt="Marca de Nexus" width="72">
</p>

# Nexus

**Asistente de IA multimodal** de [Cortech](https://cortechcol.com). Atiende en un chat publicado, recomienda el servicio, guarda el lead y agenda la cita.

> **Código fuente privado · Showcase.**
> El código de producción vive en un servidor privado y no está en este repositorio. Aquí solo se documenta lo que Cortech publica en la demo y en el portafolio.

<p align="center">
  <a href="https://cortechcol.com/nexus/">
    <img src="assets/demo.gif" alt="Demo del Asistente Nexus: chat con sugerencias, archivo adjunto y mensaje de texto" width="380">
  </a>
</p>

<p align="center">
  <a href="https://cortechcol.com/nexus/"><strong>Abrir la demo en vivo</strong></a>
</p>

## Qué es

Nexus es el agente de atención al cliente de Cortech. En el mismo chat entiende texto, fotos, notas de voz, videos y PDF, recomienda el servicio que encaja, guarda los datos y agenda la cita.

Está hecho con n8n y OpenAI. La demo pública está en [cortechcol.com/nexus](https://cortechcol.com/nexus/) y el portafolio la presenta como demo interactiva, con un recorrido de [1:20](https://cortechcol.com/_assets/videos/nexus.mp4).

Al abrir el chat, Nexus se presenta así: ayuda a elegir la automatización, resuelve dudas y agenda una videollamada. Se le puede escribir, o enviarle una nota de voz, una foto del proceso, un video o un PDF.

## Problema que resuelve

Quien pregunta por una automatización no siempre llega con un formulario. Manda una nota de voz, una foto del proceso, un video o un PDF, y necesita tres cosas: que le digan qué servicio le sirve, que le guarden los datos y que le quede la cita.

Eso es lo que hace la demo de Nexus sobre el portafolio de Cortech:

- recomienda un servicio del catálogo
- guarda el lead en PostgreSQL
- agenda una videollamada

Los precios que muestra son referenciales. El anticipo de la cita es un pago simulado: la página de pago avisa que no se procesa ningún cobro real ni se piden datos de tarjeta.

## Funcionalidades clave

- **Texto, imágenes, notas de voz, videos y PDF.** También acepta un archivo de texto. Imágenes, audio y video van hasta 20 MB en la indicación del chat. Si el formato no sirve, pide imagen, audio, video, PDF o texto.
- **El chat dice en qué va.** Analizando la imagen, transcribiendo el audio, viendo el video o leyendo el documento.
- **Nota de voz desde el micrófono**, con transcripción visible.
- **Respuesta en texto o en voz.** En voz, habla y deja la transcripción. Si el audio no sale, la respuesta queda escrita.
- **Español e inglés**, con el idioma del chat.
- **Servicios del portafolio**, para pedir más detalle desde el propio chat: agente de WhatsApp con IA, automatizar con n8n, CRM con IA, agente de voz, ver precios y agendar un diagnóstico gratis.
- **Precios referenciales de la demo** (no son una cotización cerrada):

  | Servicio | Referencia |
  | --- | --- |
  | Agente de IA WhatsApp y redes | desde USD 450 |
  | Automatizaciones con n8n | desde USD 300 |
  | CRM con IA | desde USD 900 |
  | Agente de voz con IA | desde USD 600 |
  | Web / landing con chat IA | desde USD 400 |
  | Diagnóstico de 30 min | Gratis |

- **Cita.** Videollamada de 30 minutos por Google Meet, en hora de Bogotá (UTC−5), con código, servicio, nombre y contacto. Se puede agregar al calendario.
- **Anticipo del 30 % simulado.** La pantalla de pago es una demostración.
- **Hablar con una persona.** El paso a humano abre WhatsApp con un resumen del caso para que Nicolás, de Cortech, continúe la conversación.
- **Aviso de la demo:** no compartir datos sensibles.

## Cómo funciona

La persona entra al chat web. nginx publica el sitio. El flujo, hecho con n8n, usa el modelo según lo que llegó y deja el lead en PostgreSQL. La respuesta puede ser texto o voz, una cita con anticipo simulado, o el paso a una persona por WhatsApp.

El diagrama reúne lo que el portafolio y la demo publican. No reconstruye el grafo interno de n8n.

```mermaid
flowchart TD
  U["Chat web: texto, voz, imagen, video y PDF"] --> NG["nginx"]
  NG --> FL["n8n"]
  FL --> LLM["GPT-4.1 mini · Whisper · Gemini"]
  FL --> DB["PostgreSQL: leads"]
  FL --> OUT["Respuesta en texto o voz, cita o WhatsApp"]
```

El detalle de cada paso está en [docs/arquitectura.md](docs/arquitectura.md).

## Stack

Lo que la propia demo lista en «Hecho con», más lo que el portafolio dice del agente:

| Pieza | Uso publicado |
| --- | --- |
| n8n | Flujo del agente de atención |
| OpenAI GPT-4.1 mini | Conversación |
| Whisper / gpt-4o-mini-transcribe | Notas de voz y audio |
| Gemini | Video |
| PostgreSQL | Leads |
| nginx | Sitio de la demo |

## Demo en vivo

- Chat: [https://cortechcol.com/nexus/](https://cortechcol.com/nexus/)
- Recorrido en video (1:20): [nexus.mp4](https://cortechcol.com/_assets/videos/nexus.mp4)
- Portafolio: [cortechcol.com](https://cortechcol.com)

La demo responde en segundos y permite arrastrar o pegar archivos. Es un demo de portafolio: precios referenciales y pagos simulados.

## Capturas

El GIF es el chat real de la demo: sugerencias de servicio, un archivo adjunto y una pregunta por escrito.

<p align="center">
  <a href="https://cortechcol.com/nexus/">
    <img src="assets/demo.gif" alt="Captura animada del Asistente Nexus en cortechcol.com/nexus" width="380">
  </a>
</p>

En la toma se ven las entradas «Agente de WhatsApp con IA», «Automatizar con n8n», «CRM con IA», «Agente de voz», «Ver precios» y «Agendar diagnóstico gratis», el cambio entre texto y voz, y el aviso de no compartir datos sensibles.

## Autor

**Nicolás Cortes Oviedo** · Cortech

- Sitio: [https://cortechcol.com](https://cortechcol.com)
- LinkedIn: [https://www.linkedin.com/in/nicolas-cortes-oviedo](https://www.linkedin.com/in/nicolas-cortes-oviedo)
- Correo: [nicolasoviedo@cortechcol.com](mailto:nicolasoviedo@cortechcol.com)
- Perfil: [https://github.com/Nicoviedo68](https://github.com/Nicoviedo68)

---

**Código fuente privado · Showcase**

[← Más proyectos en el perfil de Nicolás](https://github.com/Nicoviedo68)
