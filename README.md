# José Carlos Parra Rivas
**AI Implementation Engineer** · Python · TypeScript · Google Cloud

I build software for the steps people often do by hand, from matching a meeting decision to its owner to finding the data pipeline that stopped reporting.

[LinkedIn](https://www.linkedin.com/in/josecparra/) · [Proyectos en español](#proyectos) · [Engineering notes](#engineering-notes)

## Selected work

| Project | What I built | Explore |
| --- | --- | --- |
| **Pana Barber** | A computer vision pilot that checks front and side photos and helps barbers compare cuts with clients. | [Try illustrated portraits](https://panabarber.indigitalsoluciones.com/) · [About Pana Barber](proyectos/panabarber.md#english) |
| **Kathana** | I built and tested a bot for farming, hunting and healing in a game. Its pretrained neural network keeps learning through use. | [Explore Kathana](https://kathana.com.mx/) · [About Kathana](proyectos/kathana.md#english) |
| **Notetaker** | A workflow that turns authorized Teams recordings into PDF minutes with owners and deadlines. | [Trace a task to its source](https://notetaker.indigitalsoluciones.com/) · [About Notetaker](proyectos/notetaker.md#english) |
| **CasaRadar** | A real estate search connected to a CRM. A buyer can start signing up on a laptop, verify an email on a phone and continue there. | [Explore listings](https://casaradar.mx/) |
| **Pulse** | A Java app for Android and Wear OS to check Codex usage, adjust alerts and review dictated messages. | [Simulate the watch](https://pulse-watch.indigitalsoluciones.com/) · [About Pulse](proyectos/pulse-watch.md#english) |
| **NEAT** | A parallel training environment for neural networks learning to play Breakout, with a graph of how connections evolve. | [Explore five sample generations](https://neat.indigitalsoluciones.com/) |
| **Contador SAT** | A local Next.js prototype for reviewing and exporting records under Mexico’s RESICO tax regime. | [Review sample records](https://contador-demo.indigitalsoluciones.com/) |
| **CMDP** | The website and catalog for Comercial Más del Pacífico, with quote requests routed to a CRM and QR validation for redemptions. | [Browse the catalog](https://comercialmasdelpacifico.mx/productos/) |
| **Whisper** | A web prototype for temporary conversations using single-use invitations, without requiring a profile. | [Open Whisper](https://whisper.indigitalsoluciones.com/) · [About Whisper](proyectos/whisper.md#english) |

The interactive examples use illustrations, sample data or prepared scenarios. The watch, tax and meeting examples run locally in your browser.

## Engineering notes

**Is it a quiet day or a missing feed?** I built a dashboard that shows which data pipelines are still receiving records. Before a daily report goes out, my Python checks verify that all 24 hours are present and that hourly counts add up to the daily total. I automated reporting with New Relic and GitHub Actions.

**When should a service stop retrying?** Several workers can amplify an outage when they retry the same GraphQL API. I implemented a shared circuit breaker in Python with Firestore to coordinate pauses and capped retries in Cloud Tasks.

**What if the confirmation never arrives?** A form may have succeeded even if the response is lost. I blocked automatic resubmission for that case and used Playwright to test the missing response.

**What happens after a change?** I configured CI/CD pipelines with GitHub Actions and Google Cloud, and used webhooks to trigger workflows from code changes and New Relic alerts.

## Proyectos

Me gusta encontrar el paso que más trabajo le cuesta a un equipo y construir una herramienta para resolverlo. Estos son algunos ejemplos de mi trabajo en IA aplicada, automatización y desarrollo web.

- **[Pana Barber](https://panabarber.indigitalsoluciones.com/)** · Guié la captura de fotos de frente y de perfil para ayudar al barbero a comparar opciones de corte. La versión pública funciona con retratos ilustrados. · [Ficha de Pana Barber](proyectos/panabarber.md)
- **[Kathana](https://kathana.com.mx/)** · Desarrollé y probé en el juego un bot para farmear, cazar y curar. Su red neuronal preentrenada sigue aprendiendo con el uso. · [Ficha de Kathana](proyectos/kathana.md)
- **[Notetaker](https://notetaker.indigitalsoluciones.com/)** · Convertí grabaciones autorizadas de Teams en minutas con tareas, responsables y fechas. El ejemplo permite volver al fragmento que sustenta cada tarea. · [Ficha de Notetaker](proyectos/notetaker.md)
- **[CasaRadar](https://casaradar.mx/)** · Conecté las consultas inmobiliarias con el CRM. Con Next.js y Supabase adapté el registro para poder iniciarlo en la computadora y terminarlo en el celular.
- **[Pulse](https://pulse-watch.indigitalsoluciones.com/)** · Desarrollé una app en Java para consultar la cuota de Codex en el reloj, configurar alertas y revisar un dictado antes de enviarlo. · [Ficha de Pulse](proyectos/pulse-watch.md)
- **[Neuroevolución con NEAT](https://neat.indigitalsoluciones.com/)** · Preparé un entorno de entrenamiento paralelo y un visor de redes neuronales. El recorrido ilustra cómo aparecen nuevos nodos y conexiones.
- **[Contador SAT](https://contador-demo.indigitalsoluciones.com/)** · Construí un prototipo local en Next.js y TypeScript para revisar expedientes de RESICO. El ejemplo usa comprobantes ficticios y permite exportar la selección.
- **[Comercial Más del Pacífico](https://comercialmasdelpacifico.mx/productos/)** · Desarrollé el sitio y el catálogo, integré las cotizaciones con el CRM y añadí la validación de canjes por QR.
- **[Whisper](https://whisper.indigitalsoluciones.com/)** · Desarrollé un prototipo de salas temporales con invitaciones de un solo uso. Para entrar no hace falta crear un perfil. · [Ficha de Whisper](proyectos/whisper.md)

**Operaciones de datos** · Construí un panel para investigar extracciones que dejaron de recibir registros. También automaticé la validación de reportes, limité reintentos simultáneos contra una API compartida y probé el caso en que un formulario se procesa pero se pierde la confirmación.

**Despliegues y alertas** · Configuré flujos de integración y entrega continua con GitHub Actions y Google Cloud. Usé webhooks para iniciar procesos a partir de cambios de código y alertas de New Relic.
