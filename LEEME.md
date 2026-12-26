# IA en acción · Cinco proyectos, cinco horas

**SEACHAD · Edición alumnos · 26 de diciembre de 2026**

Empieza por `index.html`. El curso contiene cinco horas independientes, cada una dividida en seis píldoras de diez minutos. Puede impartirse en cinco días de una hora o en sesiones de dos, dos y una hora.

| Hora | Actividad | Presentación |
|---|---|---|
| 1 · Rescata un prompt | [Abrir](Hora_01_Plan_con_presupuesto.html) | [PowerPoint](presentaciones/Hora_01_Plan_con_presupuesto.pptx) |
| 2 · Misterio documental | [Abrir](Hora_02_Misterio_documental.html) | [PowerPoint](presentaciones/Hora_02_Misterio_documental.pptx) |
| 3 · Agente de archivos | [Abrir](Hora_03_Agente_de_archivos.html) | [PowerPoint](presentaciones/Hora_03_Agente_de_archivos.pptx) |
| 4 · Mi primera web | [Abrir](Hora_04_Mi_primera_web.html) | [PowerPoint](presentaciones/Hora_04_Mi_primera_web.pptx) |
| 5 · Palabras en equipo | [Abrir](Hora_05_Palabras_en_equipo.html) | [PowerPoint](presentaciones/Hora_05_Palabras_en_equipo.pptx) |

Esta edición contiene únicamente material para alumnos. El guion docente se distribuye aparte y no forma parte del sitio público.

## Qué hay dentro

- Cinco PowerPoint editables de 9 diapositivas: portada, seis píldoras, cierre y práctica adicional. Las diapositivas son breves y las notas amplían conceptos, ejemplos y trucos.
- Cinco HTML autónomos: explicaciones, retos, prompts copiables, preguntas con respuesta razonada, temporizador, notas, progreso local y exportación del cuaderno.
- Las prácticas permiten mejorar prompts, buscar fuentes, explorar un grafo, organizar archivos virtuales, crear una web y jugar una partida local.
- Materiales de práctica: carpeta ZIP, skill descargable, documentos ficticios, prompts y archivos generados desde las actividades.
- Código de los laboratorios como referencia y backend opcional para salas entre dispositivos.

## Publicar en GitHub Pages

1. Descomprime el paquete y sube su **contenido**, conservando las carpetas. `index.html` debe quedar en la raíz del repositorio.
2. En **Settings → Pages**, elige la rama que contiene los archivos y `/(root)` como carpeta de publicación.
3. Espera al despliegue y abre la URL que muestre GitHub. Comprueba los enlaces y las descargas.

La guía [PUBLICAR_EN_GITHUB_PAGES.md](PUBLICAR_EN_GITHUB_PAGES.md) desarrolla los pasos. La configuración de cuentas y repositorios se prepara antes del taller.

## IA y juego compartido

Las actividades no llaman a modelos ni contienen claves API. Las respuestas preparadas y las simulaciones se identifican en la interfaz. Para trabajar con una IA real, usa los prompts en una aplicación autorizada para la edad del grupo y las herramientas disponibles. Cada práctica explica qué viene preparado, qué haces y qué puedes conservar. Usa «Entender mejor» cuando necesites más detalle.

La demo del juego funciona en un dispositivo. **Las salas entre móviles requieren desplegar el backend opcional**, siguiendo [backend_juego/README.md](backend_juego/README.md). La interfaz sigue alojada en Pages. El backend usa Cloudflare Workers y Durable Objects; se entrega el código y las instrucciones, sin desplegarlo en ninguna cuenta.

El progreso se guarda en el navegador, sin sincronización entre dispositivos. Exporta el cuaderno y el JSON para conservarlo. La exportación de progreso no contiene tokens ni identidad del juego.

## Editar el material

Los PPTX son editables en una aplicación compatible con PowerPoint. Los HTML contienen sus estilos, datos y JavaScript; se pueden modificar sobre una copia. Los archivos de `fuentes_laboratorios` facilitan localizar la lógica. Cambiar una fuente suelta no cambia automáticamente el HTML: actualiza también el script integrado que se sirve al alumnado.

La hora 5 propone un cambio concreto de código: pasar de uno a dos puntos por acierto, actualizar el mensaje y comprobar la regla. El selector de tres o cinco palabras ya forma parte de la plantilla y sirve para practicar configuración.

## Verificación

Los datos del curso son ficticios. Las fuentes oficiales se incluyen en las actividades y notas. Revisa las condiciones y tarifas vigentes de los servicios externos al impartirlo.

Material y código generados con ChatGPT. Owner Seachad - (FGV).
