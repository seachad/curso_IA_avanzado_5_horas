# IA en acción · Cinco días, cinco proyectos

**SEACHAD · Edición alumnos · 26 de diciembre de 2026**

Empieza por [index.html](index.html). Cada día dura una hora y contiene seis píldoras de diez minutos: **2 para entender, 6 para practicar y 2 para revisar**. También se pueden agrupar las sesiones en dos, dos y una hora, conservando el comienzo y cierre de cada proyecto.

| Día | Actividad | Presentación |
| --- | --- | --- |
| 1 · Rescata un prompt | [Abrir](Hora_01_Plan_con_presupuesto.html) | [PowerPoint](presentaciones/Hora_01_Plan_con_presupuesto.pptx) |
| 2 · El misterio del trofeo | [Abrir](Hora_02_Misterio_documental.html) | [PowerPoint](presentaciones/Hora_02_Misterio_documental.pptx) |
| 3 · Un agente pone orden | [Abrir](Hora_03_Agente_de_archivos.html) | [PowerPoint](presentaciones/Hora_03_Agente_de_archivos.pptx) |
| 4 · Tu primera web publicada | [Abrir](Hora_04_Mi_primera_web.html) | [PowerPoint](presentaciones/Hora_04_Mi_primera_web.pptx) |
| 5 · Palabras en equipo | [Abrir](Hora_05_Palabras_en_equipo.html) | [PowerPoint](presentaciones/Hora_05_Palabras_en_equipo.pptx) |

## Cómo utilizar cada día

La pantalla presenta una idea, un diagrama y una acción. **Entender mejor** abre conceptos, ejemplos, tips y explicaciones. **Cómo hago esta práctica** aclara qué viene preparado, qué haces y qué conservas. Las presentaciones tienen diez diapositivas breves, con ampliación en notas: portada, mapa, seis bloques, cierre y apoyo.

En **Conceptos y materiales** consulta el mapa del día y abre solo las definiciones que necesites. Cada ficha incluye un ejemplo y una confusión que debes evitar. Las tres preguntas iniciales recuperan lo anterior; las tres finales y tres explicaciones con tus palabras comprueban lo aprendido. Están dentro de la primera y última píldoras, sin añadir tiempo a la sesión.

**Mi cuaderno** conserva la modalidad y una evidencia: acción observada, resultado y comprobación. La página no califica automáticamente tu explicación libre. Exporta el cuaderno y el progreso al terminar; el guardado del navegador no sincroniza equipos y puede perderse al borrar sus datos. La exportación de progreso no contiene tokens ni identidad del juego.

## Preparación gratuita

El primer artifact incluye instrucciones para las cuentas y herramientas. Los días 1 y 2 usan ChatGPT Free mediante copiar y pegar. Antes del día 3 se preparan GitHub Free, VS Code y Copilot Free para trabajar con un agente sobre archivos ficticios; el repositorio de Pages se utiliza el día 4. No hacen falta claves API, compras, créditos de pago ni PowerPoint. Revisa edad y permiso familiar antes del registro.

Copilot Free tiene uso limitado por créditos de IA y selección automática de modelos. Las funciones y límites pueden cambiar; comprueba el acceso antes de clase. SKILL.md contiene un procedimiento y se puede aportar como instrucciones si el cliente no la detecta. No concede permisos ni instala herramientas por su nombre. Consulta [configuración de Copilot](https://code.visualstudio.com/docs/setup/copilot) y [créditos de IA](https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing).

## Qué funciona de verdad

Los cinco HTML son aplicaciones programadas y **no tienen un LLM conectado**. El buscador del caso recupera documentos por palabras, el simulador de archivos trabaja en una representación virtual, el editor produce HTML real y el juego ejecuta reglas.

La IA real se utiliza en el chat o en el agente externo. Observa qué contexto recibe y qué herramienta actúa. Si falta acceso o cuota, analiza la [demostración real registrada](materiales/Demostracion_agente_real.md) y ensaya en el simulador; conserva la etiqueta correspondiente. Observar una ejecución registrada no equivale a haberla ejecutado tú.

| Material | Para qué sirve |
| --- | --- |
| [Kit_agente_gratuito.zip](materiales/Kit_agente_gratuito.zip) | Archivos ficticios, proyecto y skill para el día 3 |
| [Demostracion_agente_real.md](materiales/Demostracion_agente_real.md) | Acciones y resultados observados de un agente real |
| [Juego_base.html](materiales/Juego_base.html) | Copia pequeña editable del juego del día 5 |

El reto del juego cambia cada acierto de uno a dos puntos, actualiza el texto y comprueba la regla. Elegir tres o cinco palabras utiliza una opción preparada y no sustituye el cambio de código. La partida local funciona en un dispositivo y no llama a un modelo por turno. Las salas entre móviles utilizan el backend del aula; publicar el cliente en Pages no crea ese servidor. La copia local no modifica las reglas de un servidor ya desplegado.

## Publicar en GitHub Pages

1. Sube el contenido del paquete del alumno conservando las carpetas. `index.html` debe quedar en la raíz del repositorio público.
2. En **Settings → Pages**, elige **Deploy from a branch**, la rama que contiene los archivos y **/(root)**.
3. Guarda, espera al despliegue y abre la URL indicada. Comprueba páginas y descargas.

[PUBLICAR_EN_GITHUB_PAGES.md](PUBLICAR_EN_GITHUB_PAGES.md) desarrolla los pasos. Guardar un commit y ver el sitio actualizado son comprobaciones distintas. Este paquete contiene únicamente material para alumnos; el guion docente se conserva aparte.

Los PPTX son editables en una aplicación compatible. Para tus proyectos trabaja sobre copias. Si modificas el curso, los archivos de `fuentes_laboratorios` sirven como referencia: cambiar una fuente suelta no actualiza automáticamente el JavaScript integrado en los HTML.

Los datos de práctica son ficticios. Las fuentes oficiales aparecen en las fichas y notas; las condiciones de los servicios se revisaron el 26 de diciembre de 2026.

Material y código preparados con ChatGPT. Owner Seachad - (FGV).

## Actualización visual · 28 de diciembre de 2026

El índice enlaza el explorador y el juego. Los 18 conceptos utilizan iconos estables, además del nombre: un chip para el modelo, bocadillo para prompt, marco para contexto, piezas para tokens, herramienta para tool y nodos para grafo. Cada ficha mantiene una definición corta y amplía con ejemplo y lecturas seleccionadas. Las PPT incorporan los mismos iconos y enlaces clicables; las explicaciones largas siguen en las notas.

El [explorador local](exploradores/index.html) presenta un ejemplo real y fijo de tokenización, un simulador de historial/contexto/resumen y el recorrido simplificado de una LLM. Para tokenizar una frase propia se enlaza Tiktokenizer. Los recursos externos son opcionales: Transformer Explainer puede descargar unos 600 MB; la visualización 3D de Brendan Bycroft requiere WebGL2.

En [juego/index.html](juego/index.html) se conservan cuatro versiones descargables. V1 y V2 suman un punto; V3 y V4 suman dos. V3 guarda en el navegador. V4 ofrece demo local y cliente para un backend V4, incluido pero no desplegado. El backend original de la práctica permanece separado. La duración del curso sigue siendo 300 minutos y esta revisión conserva el progreso existente.
