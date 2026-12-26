# Servidor de aula · Palabras en equipo

Este directorio contiene el **backend opcional** del laboratorio de la hora 5. El módulo HTML funciona sin él en modo **demo local, un dispositivo**. Para crear una sala y unirse desde varios móviles se despliega este servidor una vez, antes de la clase.

**GitHub Pages sirve los archivos estáticos. No ejecuta este servidor ni sincroniza las salas por sí solo.** El modo compartido conecta la página de Pages con un Worker de Cloudflare y un Durable Object por sala. La aplicación no realiza llamadas a modelos de IA.

## Qué incluye

- Crear una sala, unirse con código de seis caracteres y elegir un apodo/equipo.
- Configurar 3 o 5 palabras por persona y turnos de 30, 45 o 60 segundos.
- Guardar palabras antes de comenzar; solo el anfitrión inicia, cierra o reinicia.
- Mostrar la palabra únicamente al jugador activo. Los demás reciben una vista filtrada del estado.
- Registrar puntos y reloj en el servidor. Un identificador por acción impide que un reintento sume dos veces.
- Recuperar la sala tras recargar usando la identidad conservada en ese navegador.
- Caducar cada sala seis horas después de su creación.

## Preparación del docente

Necesitas Node.js, npm y una cuenta propia de Cloudflare con acceso a Workers y Durable Objects. Usa la cuenta del docente para desplegar; no necesitas que cada alumno abra una cuenta de Cloudflare.

Los Durable Objects con almacenamiento SQLite están disponibles en el plan gratuito de Workers, sujeto a sus límites. El código utiliza esa modalidad mediante `new_sqlite_classes`. **Gratis no significa capacidad ilimitada**: revisa las cuotas vigentes en la documentación antes de la clase. El servidor no usa Workers AI ni una API de modelos.

1. Descomprime el paquete del curso y abre una terminal en `backend_juego`.
2. Edita `wrangler.jsonc`:
   - Elige un `name` único y sencillo, por ejemplo `palabras-aula-fernando`.
   - Sustituye `https://TU_USUARIO.github.io` por el **origen** real de tu página. Si tu curso está en `https://ejemplo.github.io/curso-ia/`, el origen es `https://ejemplo.github.io`, sin la ruta del repositorio.
   - Conserva los orígenes localhost solo si vas a hacer pruebas locales.
3. Ejecuta estos comandos:

```bash
npm install
npx wrangler login
npx wrangler deploy
```

`wrangler login` abre la autorización de tu cuenta. El despliegue imprime una URL similar a `https://palabras-aula-fernando.tu-cuenta.workers.dev`. No pegues contraseñas ni tokens del panel en el HTML.

4. Abre esa URL añadiendo `/health`. Debes recibir un JSON con `"ok": true`.
5. Abre la **Hora 05** desde tu GitHub Pages y entra en **Laboratorio → Sala · varios dispositivos**.
6. Copia la URL del Worker (sin `/health`) en el campo del laboratorio. El anfitrión crea la sala; el resto usa esa misma URL y el código de sala para unirse.
7. Prueba con dos navegadores o dos perfiles independientes antes de la clase. Dos pestañas del mismo navegador comparten el almacenamiento de la página y pueden recuperar la misma identidad.

Los comandos anteriores despliegan el backend. Este material lo entrega preparado: **no se ha desplegado automáticamente en tu cuenta**.

## Probar el juego antes de la sesión

Realiza una partida corta con dos personas/equipos. Marca estas comprobaciones en el HTML:

1. El anfitrión crea una sala con 5 palabras y 30 segundos.
2. Otro navegador se une con el código y equipo distinto.
3. Guardar 3 palabras da un aviso; guardar 5 funciona.
4. El anfitrión no puede iniciar hasta que todos hayan aportado sus palabras.
5. Al comenzar, solo la persona activa recibe la palabra. El rival ve “Escucha e intenta adivinar”.
6. “Acertada” suma exactamente 1 y reduce las palabras pendientes. “Pasar” conserva la cantidad pendiente.
7. Al acabar el reloj, pasa al siguiente participante; el anterior ya no puede puntuar.
8. Recarga ambos navegadores: conservan sala, rol, puntos e identidad.
9. El anfitrión cierra y puede reiniciar con los mismos participantes.

El cliente lee el estado cada 2,5 segundos. Es una implementación sencilla para el taller; los cambios pueden tardar ese intervalo en aparecer en el resto de móviles. La autoridad del reloj y de los puntos es el servidor, aunque un dispositivo tarde en refrescar su pantalla.

## Pruebas automáticas incluidas

Desde `backend_juego`, ejecuta `npm test` con Node.js 20 o posterior. Las 25 comprobaciones llaman al mismo Worker y a la misma clase de sala con almacenamiento simulado: validan reglas, permisos, visibilidad, idempotencia y recuperación. No sustituyen la comprobación en tu Cloudflare desplegado ni las pruebas en móviles reales. No necesitan una cuenta ni consumen servicios externos.

Para jugar en equipos, recomendamos cuatro personas o más y grupos equilibrados. Dos identidades son suficientes para probar el flujo técnico.

## Qué cambiar durante la hora

La plantilla ya contiene los selectores de palabras y segundos. Elegir 3 o 5 palabras sirve para comprobar configuración; **el trabajo de construcción consiste en modificar una regla o función en los archivos y probarla**. Elige un solo reto.

### Reto principal: un acierto vale 2 puntos

1. Haz una copia de `Hora_05_Palabras_en_equipo.html`. Dentro de su JavaScript, localiza `localAction`, rama `type==='correct'`: cambia `local.scores[player.team]+=1` por `local.scores[player.team]+=2`.
2. En `gameHtml`, cambia la frase que anuncia “Un acierto suma 1 punto” por “Un acierto suma 2 puntos”.
3. Si la clase usará salas, aplica la misma regla en `src/worker.js`, método `GameRoom.act`, rama `body.type === 'correct'`: cambia `room.scores[player.team] += 1` por `room.scores[player.team] += 2`.
4. Actualiza en `test.mjs` los resultados de puntos que antes esperaban 1 para que esperen 2. Conserva el control de que repetir el mismo identificador no suma otra vez.
5. Prueba: un acierto → 2; dos aciertos → 4; pasar → mismos puntos; recargar → mismos puntos. Documenta por separado la demo y el servidor.
6. El docente despliega el backend cambiado con `npm run deploy`; el alumnado publica su HTML en Pages después de verificarlo. Cambiar solo el HTML no modifica la regla del servidor.

El encargo descargable del laboratorio incluye estos criterios para el agente. También puede usar el archivo de referencia `fuentes_laboratorios/lab5.js`, si está incluido en el paquete. El navegador ejecuta el JavaScript **integrado en el HTML**, por lo que cambiar solo la referencia suelta no actualiza la página.

### Variante 2: pasar resta un punto, sin resultados negativos

En la rama `pass` de `localAction` y, si procede, de `GameRoom.act`, añade la regla de restar con suelo cero al equipo activo: `Math.max(0, puntosActuales - 1)`. La palabra debe seguir moviéndose al final del mazo. Actualiza el texto de ayuda y comprueba tres casos: pasar con 0 conserva 0; pasar con 2 deja 1; repetir el mismo `actionId` no vuelve a restar. Es una nueva regla, no un nuevo botón.

### Variante 3: resultado que explica la diferencia

Modifica `gameHtml` para calcular y mostrar la diferencia entre puntuaciones. Si el resultado es 4–2, debe decir “Coral gana por 2 puntos”; si es 3–3, debe decir “Empate, ambos equipos tienen 3”. Usa una condición para el empate y evita mostrar una diferencia negativa. Esta mejora se puede hacer por completo en el HTML, sin desplegar otra versión del servidor.

Usa un ciclo pequeño: objetivo y prueba esperada → cambio → prueba → revisión. Máximo dos vueltas durante la clase. El despliegue y las cuentas se preparan antes, fuera de los 60 minutos. Para una sesión en la que el alumnado solo publique en Pages, la variante de resultados requiere menos preparación; el modo multijugador usa el backend que ya preparó el docente.

## Estado e identidad

| Dato | Dónde se guarda | Qué ocurre al recargar |
|---|---|---|
| URL del servidor, código y token del jugador | Almacenamiento local del navegador | Permite volver a pedir la vista del mismo jugador |
| Participantes, palabras, puntuación, turno y fin del reloj | Durable Object de la sala | El servidor mantiene la partida |
| Palabra visible | Vista filtrada del servidor | Solo vuelve al jugador activo |
| Demo sin servidor | Solo el navegador | Se recupera en ese mismo navegador; no se comparte con otros |

El token de jugador es una credencial local y no se incluye en la exportación de la prueba. No compartas capturas del almacenamiento del navegador. Si borras los datos del sitio o sales eliminando tu identidad, no hay una cuenta ni recuperación por correo que permita rescatar ese jugador. Crea una nueva partida para el taller si esto ocurre.

## API para inspeccionar con el agente

| Método | Ruta | Uso |
|---|---|---|
| GET | `/health` | Comprobar servicio |
| POST | `/rooms` | Crear: `nickname`, `team`, `wordsPerPlayer`, `turnSeconds` |
| POST | `/rooms/CODIGO/join` | Unirse: `nickname`, `team` |
| GET | `/rooms/CODIGO` | Obtener vista del jugador; requiere Bearer token |
| POST | `/rooms/CODIGO/action` | Acción con `type`, `actionId` y datos según acción; requiere Bearer token |

Acciones: `submit_words`, `start`, `begin_turn`, `correct`, `pass`, `end_turn`, `finish`, `reset`. La creación y unión devuelven `{token, room}`. Las otras respuestas devuelven `{room}`. Las respuestas de error contienen `{error}`. El cliente guarda el identificador de una acción de resultado incierto para reintentar la misma acción, sin duplicar su efecto.

## Alcance del prototipo

Es material de aula para grupos pequeños: máximo 12 participantes por sala, dos equipos, una ronda hasta agotar palabras y sesiones temporales. Las palabras de diferentes personas pueden coincidir; no se permite repetir una palabra dentro de la propia lista. Pasar mueve la palabra al final de las pendientes.

No contiene registro de cuentas, moderación, recuperación de identidad, expulsión de jugadores ni controles de abuso para un servicio público de gran volumen. El código de sala es una invitación a participar mientras esté en el vestíbulo. CORS limita qué páginas pueden llamar desde un navegador; **no es autenticación ni un control de acceso suficiente por sí solo**. Para mantenerlo privado a escala o publicarlo como producto, añade los controles correspondientes antes de abrirlo fuera del aula.

## Fuentes oficiales

- [GitHub Pages: sitio estático](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [Durable Objects: concepto](https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/)
- [Precios y límites de Durable Objects](https://developers.cloudflare.com/durable-objects/platform/pricing/)
- [Workers: despliegue con Wrangler](https://developers.cloudflare.com/workers/wrangler/commands/#deploy)
- [Durable Objects: migraciones](https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/)

Preparado para el curso de SEACHAD. Código generado por ChatGPT, owner Seachad - (FGV).
