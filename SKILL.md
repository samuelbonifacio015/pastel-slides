---
name: pastel-slides
description: Genera presentaciones HTML autocontenidas estilo PPT horizontal 16:9 con colores pastel, tipografías Asap + JetBrains Mono, tarjetas muy redondeadas, un dibujo SVG animado por sección, íconos SVG, entrada suave de elementos, navegación con flechas y botones, preguntas con respuesta al clic, tarjetas «Ojo» y casilla «Repasado» guardada en el navegador. Úsalo siempre que el usuario pida una presentación, diapositivas, «PPT en HTML», exposición, sustentación, defensa de proyecto, repaso por roles o temas, material para estudiar con preguntas, o diga «como el HTML pastel / el de FullTank», aunque no mencione HTML ni este skill.
---

# Presentaciones pastel en HTML

El resultado es **un solo archivo `.html`** que se abre con doble clic. No necesita build: solo carga Google Fonts y, sin internet, usa fuentes de respaldo.

`assets/template.html` ya trae el diseño, los íconos, las animaciones y la navegación. El camino normal es copiarla y reemplazar el bloque `DECK` (entre `DECK START` y `DECK END`) con el contenido.

## La plantilla es una base, no una jaula

Cada presentación puede pedir algo distinto, y la plantilla se puede adaptar. Lo que define el estilo, y **se mantiene**:
- fondos pastel por sección y texto azul marino (`--ink`);
- Asap + JetBrains Mono;
- tarjetas muy redondeadas (unos 30 px);
- dibujos SVG animados con las variables de color;
- entrada escalonada suave;
- respeto por `prefers-reduced-motion`;
- 16:9 a 1600×900;
- navegación con teclado y botones.

Todo lo demás **puede variar** según el pedido o el tema:
- paletas (por ejemplo, otra gama pastel para el color de una marca, o un modo oscuro suave);
- cantidad de paletas;
- tamaños;
- distribución de una diapositiva;
- nuevos tipos de diapositiva: línea de tiempo, comparación lado a lado, cifra grande, imagen con texto, agenda, equipo…
- quitar partes que sobran: índice, casillas, pistas de la portada, barra de puntos.

Al variar:
- **Empieza por los datos.** Si basta con un campo nuevo o un `type:"html"`, úsalo.
- **Si cambias el motor o el CSS,** hazlo en la copia de salida, nunca en `assets/template.html`. Agrega un renderer nuevo a `RENDER` o reglas CSS nuevas en lugar de reescribir las que existen.
- **Usa los tokens existentes** en todo lo nuevo: `--ink`, `--soft`, `--accent`, `.card` y `rise`. Así lo nuevo se ve de la misma familia.
- **Si el usuario trae su propia plantilla o una presentación anterior que quiere seguir,** úsala como base en lugar de `template.html` y aplica estas mismas reglas sobre ella.

## Flujo

1. **Entiende el material.** Lee las fuentes que da el usuario (repos, informe, PDF del curso, apuntes). Si es una entrega académica con rúbrica o enunciado, revísalos para que las preguntas apunten a lo que se evalúa.
2. **Entrevista breve** (AskUserQuestion, en español) si falta algo de esto:
   - cuántas secciones habrá y de qué;
   - qué tipos de diapositiva lleva cada sección (preguntas y «Ojo» solo tienen sentido en defensas o repasos);
   - si quiere la casilla «Repasado»;
   - la ruta de salida (por defecto `C:\Users\crama\Desktop\<Nombre>.html`).
3. **Copia la plantilla** a la ruta de salida (Copy-Item o cp) y reemplaza el objeto `DECK` con Edit: el texto entre `const DECK = {` y el comentario `DECK END`. Si necesitas variar el diseño, aplica la sección anterior. Con `review:false`, el cierre muestra solo `cards` y `say`, sin resumen de avance.
4. **Dibuja un SVG animado por sección** y el `hero` de la portada. Sigue `references/illustrations.md`, que trae las reglas, el catálogo de clases de animación y 7 ejemplos reales.
5. **Verifica en el navegador** (sección «Verificación») y entrega el archivo con SendUserFile.

## Estructura del DECK

```js
const DECK = {
  id: "slug-unico",            // clave de localStorage; cámbiala en cada presentación
  title: "Título de la pestaña",
  brand: "Curso · Proyecto",   // texto gris de la cabecera
  review: true,                // false = sin casillas «Repasado» ni resumen final
  levels: ["Básica","Por dentro","Difícil"],  // etiquetas de nivel 1/2/3 de las preguntas
  icons: { },                  // íconos extra {id:'<path …/>'} en viewBox 24x24
  indexTitle: "Contenido",
  cover: { pill:["TB2","Sustentación"], title, subtitle, lead, hero:`<svg interior>`, hints:true, foot },
  sections: [ { short, name, sub, icon, illu:`<svg interior>`, slides:[ … ] } ],
  closing: { title, sub, cards:[[título, texto]], say }   // opcional
};
```

El motor genera solo la portada, el índice (con tarjetas por sección), la píldora «N · Corto · j/n», los puntos de la barra inferior y el resumen final. Cada sección toma una de las 8 paletas pastel (celeste, rosa, durazno, lila, menta, amarillo, aqua, lavanda), que se repiten en ese orden.

Íconos disponibles: `chip, wave, signal, filter, shield, gauge, devices, lock, chart, cloud, db, users, book, gear, rocket, flag, star, check, money, globe, warn, bulb, q, code`.

### Tipos de diapositiva (`type`)

Cada slide puede llevar `chip` (texto del chip de estado; `""` lo oculta), y `title`/`sub` donde aplique.

| type | Campos | Para qué |
|---|---|---|
| `points` | `intro`, `points[]`, `aside` opcional | Explicación principal. La primera diapositiva de la sección muestra el dibujo `illu` junto al título; `illu:""` lo quita y `illu:\`…\`` lo pone en otra. |
| `code` | `blocks:[{src, txt, big?}]` | Código o comandos reales. Las líneas o finales con `//`, `#` o `-- ` salen en gris. `big:true` es para una sola línea grande. |
| `questions` | `qs:[[nivel 1-3, pregunta, respuesta]]` | Preguntas que se responden al hacer clic. Se acomodan en 3 columnas si hay más de 4, y en 2 si no. Lo ideal son 4 o 6. |
| `warnings` | `cards:[[título, qué pasa, cómo responder?]]`, `say`, `answerLabel` | Tarjetas «Ojo» con lo que falta o no coincide, más una frase resumen. |
| `cards` | `cards:[[título, texto]]`, `cols`, `tint`, `illu`, `say` | Una cuadrícula libre de tarjetas. |
| `html` | `html` | Una salida para algo especial; úsala poco. |

El `aside` de `points` acepta una de estas formas:
- `{flow:[[paso, detalle]], hot:índice, tags:[[clave, valor]]}`
- `{table:{title, head:[], rows:[[]]}}`
- `{cards:[[t, txt]]}`
- `{html}`

Todos los textos admiten HTML en línea: `<b>`, `<code>` y `<span class="mono">`. Los textos de `code.txt` se escapan solos.

## Criterios de contenido

- **Cabe en 1600×900 sin scroll.** Esta es la restricción que más se rompe. Valores orientativos:
  - `points`: 5 viñetas de unas 25 palabras.
  - `flow`: 5 pasos o menos.
  - `code`: unas 22 líneas en total por diapositiva, de 95 caracteres como máximo (`white-space:pre`, no hace salto de línea).
  - `questions`: respuestas de unas 45 palabras.
  - `warnings`: 4 tarjetas o menos.
  - Si no cabe, divide en dos diapositivas en vez de achicar la letra.
- **Rigor.** En defensas, afirma solo lo que respalda el código o el documento, y pon lo que no está en `warnings`. Una tarjeta «Ojo» honesta vale más que un dato inventado que el profesor puede desmentir.
- **Código real.** Pon en `src` la ruta, el commit o la rama de donde sale. Puedes recortar con `…`, pero no inventes código.
- **Preguntas útiles.** Combina niveles (básica, «por dentro», difícil). La respuesta debe poder decirse en voz alta en 20 segundos.
- **Español** sin jerga en inglés sin explicar, salvo nombres de tecnologías y de código.

## Verificación

El navegador integrado no abre `file://`. Sirve una **copia** desde una carpeta temporal con Node:

```powershell
$d="$env:TEMP\pastel-preview"; New-Item -ItemType Directory -Force $d | Out-Null; Copy-Item "<ruta>.html" "$d\index.html"
node -e "require('http').createServer((q,s)=>{s.setHeader('Cache-Control','no-store');require('fs').createReadStream(process.argv[1]).pipe(s)}).listen(8765,'127.0.0.1')" "$d\index.html"
```

El servidor de Node hay que lanzarlo en segundo plano. Abre `http://127.0.0.1:8765/?v=1` (sube `v` en cada recarga) y ejecuta en la página este detector de desbordes. Abre todas las respuestas antes de medir, porque es el caso más largo, y apaga las animaciones mientras mide (la entrada escalonada desplaza los elementos 18 px y da falsos positivos):

```js
const st=document.createElement('style');st.textContent='*{animation:none!important;transition:none!important}';document.head.append(st);
const bad=[];document.querySelectorAll('.q').forEach(q=>q.classList.add('open'));
document.querySelectorAll('.slide').forEach((s,i)=>{s.classList.add('on');
  const lim=s.getBoundingClientRect().bottom-92*(s.getBoundingClientRect().height/900);
  s.querySelectorAll('*').forEach(e=>{const r=e.getBoundingClientRect();if(r.height&&r.bottom>lim+1)bad.push(i+1)});
  s.querySelectorAll('pre,.q,.gap,.card').forEach(e=>{if(e.scrollHeight>e.clientHeight+2||e.scrollWidth>e.clientWidth+2)bad.push(i+1)});
  s.classList.remove('on')});
document.querySelectorAll('.q').forEach(q=>q.classList.remove('open'));st.remove();show(cur);[...new Set(bad)]
```

Debe devolver `[]`. Además:
- revisa la consola (sin errores);
- toma una captura de cada dibujo, buscando etiquetas que se pisen;
- prueba las flechas y un clic en una pregunta.

Al terminar, detén el servidor y borra la carpeta temporal.
