# Publicar el curso en GitHub Pages

**SEACHAD · Guía de publicación · 26 de diciembre de 2026**

El paquete contiene una página de entrada y cinco actividades HTML. Cada actividad lleva su interfaz, contenidos y laboratorio en el propio archivo. Los PowerPoint se enlazan como descargas dentro de la estructura del paquete.

La entrega no publica ni modifica ningún repositorio por sí sola. Estos pasos permiten subirla a un repositorio que controles.

## 1. Preparar la carpeta

Usa exclusivamente el ZIP de alumnos para Pages. Descomprímelo en una carpeta nueva y localiza `index.html`. Esa es la entrada del curso. Junto a ella deben quedar los cinco HTML de las horas, las carpetas de presentaciones y materiales que incluya el paquete, y los materiales para alumnos. La edición docente queda fuera de este repositorio público.

Conserva los nombres de archivos y carpetas. Los enlaces usan rutas relativas para funcionar bajo la dirección de un repositorio. No subas el ZIP sin descomprimir esperando que Pages lo convierta en una web.

El archivo `.nojekyll`, cuando está incluido, indica que se sirven los archivos sin procesarlos como un sitio Jekyll. No hace falta editarlo.

## 2. Crear o elegir el repositorio

1. En GitHub, crea un repositorio para el curso o utiliza uno de práctica autorizado.
2. Elige la visibilidad y el plan compatibles con GitHub Pages en tu cuenta. Para un taller público suele ser sencillo usar un repositorio público con materiales ficticios.
3. No incluyas claves privadas, documentos personales ni archivos de configuración con secretos.
4. Sube el **contenido de la carpeta publicada**, de modo que `index.html` quede en la raíz si vas a publicar desde la raíz.
5. Revisa que se han incluido las subcarpetas y los archivos descargables. Si la interfaz web limita la carga, usa Git o GitHub Desktop para subir la estructura completa.
6. Guarda los archivos con un mensaje de commit descriptivo, por ejemplo: `Añade curso de IA de cinco horas`.

No hace falta un dominio propio para empezar. GitHub ofrece una URL de Pages para el sitio.

## 3. Activar Pages

1. Abre el repositorio y entra en **Settings → Pages**.
2. En la configuración de construcción y despliegue, selecciona publicación desde una rama si esa opción está disponible en tu repositorio.
3. Elige la rama que contiene la entrega, normalmente `main`, y la carpeta **`/(root)`** si `index.html` está en la raíz.
4. Guarda la configuración.
5. Consulta el estado del despliegue. Puede tardar un tiempo en completarse.
6. Copia la URL del sitio que muestra GitHub cuando esté disponible.

También puede publicarse desde `/docs`, pero en ese caso todo el contenido del sitio debe estar dentro de esa carpeta y la fuente de Pages debe apuntar a ella. Para esta entrega, la raíz es la opción más fácil de seguir.

La URL de un sitio de proyecto suele tener la forma `https://USUARIO.github.io/REPOSITORIO/`. Es un ejemplo de estructura: usa la dirección real que muestre tu repositorio, no inventes una a partir del nombre.

## 4. Comprobar la publicación

| Prueba | Resultado esperado |
|---|---|
| Abrir la URL pública | Aparece la portada del curso |
| Entrar en cada una de las cinco horas | Carga el HTML correspondiente |
| Cambiar de píldora y abrir la práctica | Navegación y controles responden |
| Completar una actividad y recargar | Se conserva el progreso local cuando el navegador permite almacenamiento |
| Exportar el trabajo | Se descarga un archivo utilizable |
| Abrir desde un móvil | No hay texto cortado ni desplazamiento horizontal general |
| Descargar cada PowerPoint | El enlace apunta al archivo correcto |
| Entrar en el juego | El modo local o conectado aparece identificado |

Si un enlace falla solo en Pages, revisa nombre de archivo, mayúsculas, subcarpetas y rutas. Si ves una versión anterior, comprueba el commit desplegado y vuelve a cargar la página después de que termine el despliegue.

## 5. Qué funciona solo con Pages

Con Pages puedes servir la portada, las cinco actividades, los materiales y los PowerPoint. Los laboratorios locales realizan sus operaciones dentro del navegador:

- Cálculos de presupuesto y consumo didáctico.
- Búsqueda sobre documentos ficticios incluidos.
- Organización virtual de archivos y creación de una skill.
- Construcción y descarga de una web estática.
- Demo local del juego y registro de progreso del alumno.

No hace falta una API de IA para estas funciones. Los prompts pueden copiarse a una aplicación externa autorizada si se quiere utilizar un modelo real.

El progreso guardado en un navegador no se sincroniza automáticamente con otros dispositivos. Cada alumno debe exportar su trabajo si quiere conservarlo o trasladarlo.

## 6. Qué necesita el juego multijugador

**GitHub Pages aloja el cliente; las salas compartidas necesitan el backend.** Subir el HTML no despliega ese servicio.

El paquete incluye la preparación del backend del juego y su documentación específica. El docente debe:

1. Desplegar el servicio de salas siguiendo el README del backend.
2. Configurar el origen de la web publicado según las instrucciones del servicio.
3. Copiar la URL del backend en la configuración del laboratorio de la hora 5.
4. Probar crear y unirse desde dos clientes independientes.
5. Comprobar palabras, roles, marcador y recuperación tras recargar.

La opción preparada utiliza Cloudflare Workers y Durable Objects. Su disponibilidad y uso dependen del plan y las cuotas vigentes. Revisa la documentación del paquete y la del proveedor antes del taller.

No debes colocar claves privadas de Cloudflare ni del proveedor de IA dentro de un HTML público. La URL del servicio de salas es una dirección de acceso, no una clave secreta.

Si no se prepara el backend, conserva el modo demo local y explica que las pruebas entre dispositivos quedan pendientes. El resto de actividades del curso sigue funcionando.

## 7. Actualizar una hora

1. Sustituye el HTML de esa hora conservando su nombre, o actualiza los enlaces de la portada si lo cambias.
2. Sustituye el PowerPoint correspondiente si también cambia la presentación.
3. Guarda un commit que explique la revisión.
4. Espera al despliegue y abre la URL real para comprobar la versión.
5. Prueba los controles afectados por el cambio.

Si cambian las reglas de puntuación del juego, mantén coherentes el cliente, el backend, la ayuda visible y las pruebas. Un texto actualizado no cambia automáticamente la lógica del servidor.

## Fuentes oficiales

- [Qué es GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).
- [Configurar la fuente de publicación](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
- [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/).
- [Qué son Durable Objects](https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/).
- [Planes y límites de Durable Objects](https://developers.cloudflare.com/durable-objects/platform/pricing/).
