# Laboratorios del curso IA en acción

Material generado por ChatGPT. Owner Seachad - (FGV).

Estos archivos contienen la lógica de los laboratorios. El constructor del curso los incorpora dentro de cada HTML, por lo que las páginas distribuidas no necesitan descargar JavaScript, fuentes ni bibliotecas externas.

## Contrato de integración

Cada archivo registra un objeto en `window.COURSE_LABS[n]`, con un método `mount(container, ctx)`. El contenedor debe ser un elemento vacío. La página anfitriona llama a `mount` una sola vez por instancia y conserva ese contenedor al cambiar de pestaña.

| Utilidad de `ctx` | Función |
| --- | --- |
| `get(key, fallback)` | Recupera un dato del laboratorio o el valor alternativo. |
| `set(key, value)` | Guarda un valor serializable en el estado de esta hora. |
| `download(filename, content, mime)` | Descarga una cadena o un `Blob` con el nombre indicado. |
| `escape(value)` | Escapa texto antes de insertarlo en HTML. |
| `toast(message)` | Muestra una confirmación o un aviso breve. |

La aplicación principal decide cómo guardar los datos; la versión entregada usa `localStorage` del mismo navegador. Las notas no se envían a ningún servicio. Las simulaciones no realizan llamadas a modelos.

## Qué hace cada archivo

- **lab1.js:** guía el proyecto «Rescata un prompt». El alumno prueba una petición vaga, detecta errores en una respuesta preparada, redacta una instrucción mejor, observa cambios del contexto y explora qué son los tokens. Exporta su antes y después y un resumen para continuar el proyecto. El feedback local es didáctico; no evalúa texto libre con una IA ni conecta una API.
- **lab2.js:** busca realmente entre seis documentos ficticios mediante coincidencias de palabras. El grafo manual permite explorar relaciones con sus evidencias. Las respuestas orientativas están escritas de antemano y se identifican como ejemplos. El prompt exportado solo incorpora los documentos recuperados. No constituye un servicio RAG ni GraphRAG con generación en vivo.
- **lab3.js:** organiza una carpeta virtual, propone un dry-run, crea una copia, verifica el resultado, corrige un fallo deliberado y permite deshacer. Descarga una carpeta ZIP real con diez archivos de práctica, LEEME y SKILL.md. La simulación no obtiene acceso al disco del alumno.
- **lab4.js:** genera una web autónoma de tres secciones con una interacción local. El alumnado puede editar el código, probarlo en un iframe con origen aislado y descargar `index.html`. El laboratorio no publica ni se conecta a GitHub.
- **lab5.js:** ofrece una demo local por turnos y un modo de salas conectado al servidor docente. La configuración, el backend y sus instrucciones se entregan en `backend_juego`.

## Ediciones recomendadas para clase

Trabajar siempre sobre una copia. Cambiar una regla pequeña, describir primero su comprobación, ejecutar el resultado y comparar con el criterio previsto. En la web del módulo 4, generar desde el formulario reemplaza intencionadamente el contenido del editor. En el módulo 5, cambiar la puntuación del cliente local no modifica la regla del servidor: hay que revisar ambos modos si se van a usar.

## Comprobaciones de entrega

Los módulos 1–4 se ejecutaron con WebKitGTK real, servidos por HTTP local, en pantallas de 1360 × 900 y de 390 × 844. Se comprobaron navegación, cuestionarios, notas, progreso, temporizador, recarga, exportaciones y las interacciones principales de cada laboratorio. Se revisaron sus capturas. El grafo móvil se ajustó para conservar el tamaño del texto, con desplazamiento dentro de su panel y un selector accesible de nodos.

La carpeta ZIP generada se abrió y verificó: doce entradas y CRC correctos. La miniweb exportada se abrió por separado y su botón funcionó en una pantalla de 390 px. Esto no sustituye la comprobación de la URL pública después de subir el curso a GitHub Pages.

Los scripts privados de QA usados en la preparación quedan fuera del funcionamiento del curso. No se necesitan para usar ni publicar los HTML.
