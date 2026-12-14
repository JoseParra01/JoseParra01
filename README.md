# Jose Carlos Parra Rivas

**Ingeniería de software · Automatización · Datos**

Desarrollo aplicaciones web con **JavaScript, React y Next.js**. También construyo procesos de datos con **Python, SQL y BigQuery** para que los equipos de operación puedan detectar y analizar incidentes.

## Proyectos seleccionados

### Reportes de operación

Una hora sin datos puede parecer una hora sin incidentes. Automaticé reportes diarios y semanales con New Relic y GitHub Actions. Antes de generar el PDF diario, un proceso que escribí en Python comprueba que la serie cubra las 24 horas y que los valores por hora sumen el total del periodo.

### Registro entre dispositivos

En una plataforma inmobiliaria, adapté el registro para que una persona pueda empezar en la computadora, confirmar su correo en el celular y continuar ahí mismo. Usé Next.js y Supabase para recuperar el paso pendiente después de iniciar sesión.

### Extracción de datos en Google Cloud

Cuando varias tareas consultan la misma API GraphQL, los reintentos simultáneos pueden agravar una falla. Implementé un *circuit breaker* en Python que usa Firestore para coordinar la pausa de las consultas. También limité los reintentos en Cloud Tasks.

### Automatización de formularios

Si un formulario se envía y la confirmación nunca llega, un segundo intento puede duplicar el registro. Con JavaScript y Playwright implementé un control que bloquea el reenvío automático en ese caso. Añadí pruebas para simular la pérdida de la confirmación.

*Estos casos resumen mis aportaciones a proyectos privados. En entrevista puedo explicar las decisiones técnicas y las pruebas de cada caso.*
