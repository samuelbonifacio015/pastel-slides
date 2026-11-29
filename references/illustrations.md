# Dibujos SVG animados

Cada sección lleva un dibujo grande junto al título de su primera diapositiva, y la portada lleva otro (`cover.hero`). En el DECK solo se escribe el **contenido interior** del `<svg>`; el motor lo envuelve en `<svg class="illu" viewBox="0 0 560 170">`.

## Reglas

- **Lienzo:** 560 × 170, con fondo blanco y esquinas redondeadas que pone el motor. Deja unos 15 px de margen.
- **Colores:** usa solo variables, así el dibujo toma la paleta de su sección:
  - `var(--ink)` para contornos y texto.
  - `var(--accent)` para lo que se mueve.
  - `var(--soft)` para rellenos suaves.
  - `#fff` y `#f4f4fa` para fondos de cajas.
  - Colores semánticos solo para estados: rojo `#e0475b`, verde `#2f9e6a`, ámbar `#b38600` / `#ffe39a`.
- **Trazo estándar:** la constante `${S}` equivale a `stroke="var(--ink)" stroke-width="4"`.
- **Texto:** `<text>` sale en Asap 15 px, peso 800. Clases disponibles:
  - `.m`: mono 13 px.
  - `.s`: 12 px, gris.
  - `.w`: blanco, para usar sobre rellenos oscuros.
  - Centra con `text-anchor="middle"`.
  - Máximo unas 4 etiquetas cortas por dibujo.
- **Composición:** el dibujo cuenta la idea de la sección en una frase visual, de izquierda a derecha (origen → proceso → resultado). Usa 2 o 3 elementos principales y 1 o 2 animaciones; si todo se mueve, nada se lee.
- **Animación suave:** bucles de 2 a 7 s con ease-in-out. Nada de parpadeos rápidos ni movimientos grandes. `prefers-reduced-motion` ya lo desactiva el motor.
- **Ids únicos:** los `id` de los `<path>` que usa `dot()` deben ser únicos en todo el documento (por ejemplo `m3a`, `m3b`), porque todos los SVG conviven en la misma página.
- **Ocupa el lienzo:** el dibujo se ve a unos 470 × 143 px, así que las cajas deben medir 80 px de ancho o más y los elementos principales tienen que llenar casi todo el ancho de 560. Un dibujo pequeño en el centro, con texto de 12 px, no se lee al proyectar. Si una etiqueta pasa de unos 14 caracteres, acórtala en vez de achicar la letra.
- **Revisa la superposición:** después de dibujar, comprueba en el navegador que ninguna etiqueta pise una caja.

## Clases de animación (ya definidas en la plantilla)

| Clase | Efecto | Uso típico |
|---|---|---|
| `flowl` | Trazo punteado que avanza (`stroke-dasharray`) | cables, flujo de datos sobre un `<path>` |
| `dot(id, dur, begin, color?)` | Punto que recorre el `<path id>` (SMIL) | mensajes que viajan, paquetes |
| `fly` (`.b`, `.c` desfasados) | Grupo que se desliza 95 px a la derecha y se desvanece | paquete saliendo, datos enviados |
| `pulse` (`.b` `.c` `.d`) + `tb` | Late (escala 1 → 1,12) | nube, nodo activo, cola |
| `blink` | Opacidad intermitente lenta | LED, «en vivo» |
| `wv` (`.b`, `.c`) | Onda que baja 46 px y se desvanece | ultrasonido, señal |
| `liq` | Líquido que se mece (scaleY desde abajo) | tanque, vaso |
| `lvl` | Nivel que baja hasta 18 % y se rellena (7 s) | consumo, batería |
| `grow` (`.b` `.c` `.d`) | Barra que crece desde abajo | gráfico de barras, métricas |
| `draw` | Línea que se dibuja (polyline, unos 320 px de largo) | gráfico de línea |
| `pop` + `tb` | Aparece con rebote y desaparece | notificación, badge |
| `alert` + `tb` | Tarjeta que aparece a mitad del ciclo de 7 s (sincronizada con `lvl`) | alerta disparada |
| `fall` + `tb` | Cae girando y se desvanece | rechazado, descartado |
| `shack` | Sube y baja 10 px | candado que se cierra |
| `spin` + `tb` | Gira (6 s) | engranaje, procesando |
| `bob` (`.b`) + `tb` | Flota arriba y abajo | ícono, personaje, globo |

`tb` (`transform-box:fill-box; transform-origin:center`) es obligatorio en las clases que escalan o rotan, para que lo hagan sobre su propio centro.

## Ejemplos reales (presentación FullTank, IoT)

**1. Sensor → microcontrolador → paquete saliendo**
```js
`<rect x="30" y="52" width="150" height="104" rx="16" fill="#f4f4fa" ${S}/>
<rect class="liq" x="34" y="104" width="142" height="48" rx="12" fill="var(--accent)" opacity=".45"/>
<text x="105" y="136" text-anchor="middle" class="s">combustible</text>
<rect x="78" y="26" width="54" height="24" rx="7" fill="var(--ink)"/>
<circle cx="94" cy="38" r="7" fill="#fff"/><circle cx="116" cy="38" r="7" fill="#fff"/>
<g stroke="var(--accent)" stroke-width="3.5" fill="none" stroke-linecap="round"><path class="wv" d="M85 58 Q105 66 125 58"/><path class="wv b" d="M85 58 Q105 66 125 58"/><path class="wv c" d="M85 58 Q105 66 125 58"/></g>
<path class="flowl" d="M132 38 H230" stroke="var(--ink)" stroke-width="3" fill="none"/>
<rect x="230" y="18" width="120" height="78" rx="12" fill="var(--soft)" ${S}/>
<rect x="268" y="36" width="44" height="34" rx="5" fill="var(--ink)"/>
<circle class="blink" cx="338" cy="30" r="5" fill="#e0475b"/>
<text x="290" y="124" text-anchor="middle">ESP32</text>
<g class="fly"><rect x="362" y="40" width="88" height="32" rx="10" fill="var(--accent)"/><text x="406" y="61" text-anchor="middle" class="m w">{level}</text></g>`
```

**2. Publicar y repartir (broker con dos suscriptores, puntos viajando)**
```js
`<path id="m3a" d="M112 86 H236" fill="none"/><path id="m3b" d="M330 76 C380 76 400 42 440 42" fill="none"/><path id="m3c" d="M330 94 C380 94 400 130 440 130" fill="none"/>
<g stroke="var(--ink)" stroke-width="2.5" stroke-dasharray="4 6" fill="none"><use href="#m3a"/><use href="#m3b"/><use href="#m3c"/></g>
${dot("m3a",2.6,0)}${dot("m3b",2.6,1.3)}${dot("m3c",2.6,1.3)}
<rect x="20" y="62" width="92" height="48" rx="12" fill="var(--soft)" ${S}/><text x="66" y="91" text-anchor="middle">ESP32</text>
<path class="tb pulse" d="M236 104 a22 22 0 0 1 8-44 a32 32 0 0 1 60-4 a24 24 0 0 1 26 48 z" fill="var(--soft)" ${S}/>
<text x="284" y="92" text-anchor="middle">HiveMQ</text>
<rect x="440" y="20" width="100" height="44" rx="12" fill="#fff" ${S}/><text x="490" y="47" text-anchor="middle">Fog API</text>
<rect x="440" y="108" width="100" height="44" rx="12" fill="#fff" ${S}/><text x="490" y="135" text-anchor="middle">Web (wss)</text>`
```

**3. Filtro: embudo, rechazado que cae, cola que late, reintento**
```js
`<g class="fly"><rect x="18" y="38" width="22" height="22" rx="5" fill="var(--accent)"/></g>
<g class="fly b"><rect x="18" y="38" width="22" height="22" rx="5" fill="var(--accent)"/></g>
<g class="fly c"><rect x="18" y="38" width="22" height="22" rx="5" fill="#e0475b"/></g>
<path d="M118 28 H226 L188 76 V116 H156 V76 Z" fill="var(--soft)" ${S}/>
<text x="172" y="54" text-anchor="middle" class="s">valida</text>
<g class="tb fall"><rect x="150" y="122" width="22" height="22" rx="5" fill="#e0475b"/></g>
<rect class="tb pulse" x="246" y="60" width="28" height="28" rx="6" fill="var(--accent)"/>
<rect class="tb pulse b" x="282" y="60" width="28" height="28" rx="6" fill="var(--accent)"/>
<rect class="tb pulse c" x="318" y="60" width="28" height="28" rx="6" fill="var(--accent)"/>
<text x="300" y="112" text-anchor="middle" class="m">cola · 500</text>
<path class="flowl" d="M350 74 H448" stroke="var(--ink)" stroke-width="3" fill="none"/>
<path d="M452 92 a18 18 0 0 1 6-34 a26 26 0 0 1 48-4 a20 20 0 0 1 22 38 z" fill="var(--soft)" ${S}/>
<text x="490" y="82" text-anchor="middle" class="s">backend</text>`
```

**4. Bifurcación con verificación (escudo → aceptado / cuarentena)**
```js
`<path id="m5a" d="M30 86 H250 C330 86 350 40 400 40" fill="none"/><path id="m5q" d="M30 86 H250 C330 86 350 130 400 130" fill="none"/>
<g stroke="var(--ink)" stroke-width="2.5" stroke-dasharray="4 6" fill="none"><use href="#m5a"/><use href="#m5q"/></g>
${dot("m5a",4,0,"#2f9e6a")}${dot("m5q",4,2,"#d9a400")}
<path d="M250 26 l46 16 v32 c0 30 -20 50 -46 60 c-26 -10 -46 -30 -46 -60 v-32 z" fill="var(--soft)" ${S}/>
<circle cx="250" cy="70" r="9" fill="var(--ink)"/><rect x="246" y="76" width="8" height="18" rx="3" fill="var(--ink)"/>
<rect x="400" y="20" width="140" height="40" rx="12" fill="#c9f0dc" stroke="#2f9e6a" stroke-width="3"/><text x="470" y="46" text-anchor="middle">ACCEPTED ✓</text>
<rect x="400" y="110" width="140" height="40" rx="12" fill="#ffe39a" stroke="#b38600" stroke-width="3"/><text x="470" y="136" text-anchor="middle">CUARENTENA</text>`
```

**5. Umbral que dispara una alerta (`lvl` + `alert` sincronizados a 7 s)**
```js
`<rect x="40" y="14" width="92" height="146" rx="14" fill="#f4f4fa" ${S}/>
<rect class="lvl" x="44" y="18" width="84" height="138" rx="10" fill="var(--accent)" opacity=".55"/>
<path d="M32 128 H146" stroke="#e0475b" stroke-width="3" stroke-dasharray="6 5"/>
<text x="152" y="133" class="s">20 % umbral</text>
<g class="tb alert"><rect x="270" y="30" width="270" height="104" rx="18" fill="#fff" stroke="var(--ink)" stroke-width="3"/>
<text x="350" y="70">Solicitud de reposición</text><text x="350" y="100" class="m">1000 − 180 = 820 L</text></g>`
```

**6. Pantalla con gráfico en vivo → teléfono con notificación**
```js
`<rect x="20" y="16" width="250" height="122" rx="10" fill="#fff" ${S}/>
<path d="M4 150 H286 L272 140 H18 Z" fill="var(--ink)"/>
<polyline class="draw" points="40,112 70,102 100,106 130,82 160,88 190,62 220,68 250,42" fill="none" stroke="var(--accent)" stroke-width="4" stroke-linejoin="round"/>
<circle class="blink" cx="252" cy="30" r="6" fill="#e0475b"/><text x="240" y="35" text-anchor="end" class="m">en vivo</text>
<path class="flowl" d="M290 84 H424" stroke="var(--ink)" stroke-width="3" fill="none"/>
<rect x="430" y="8" width="92" height="154" rx="16" fill="#fff" ${S}/>
<g class="tb pop"><rect x="438" y="52" width="76" height="44" rx="10" fill="var(--soft)"/><text x="476" y="79" text-anchor="middle" class="s">Nueva entrega</text></g>`
```

**7. Seguridad: secreto → hash, candado que se cierra**
```js
`<rect x="20" y="56" width="130" height="44" rx="12" fill="#fff" stroke="var(--ink)" stroke-width="3"/><text x="85" y="83" text-anchor="middle" class="m">tk_8f2c…</text>
<path class="flowl" d="M150 78 H214" stroke="var(--accent)" stroke-width="3" fill="none"/><text x="182" y="66" text-anchor="middle" class="s">SHA-256</text>
<rect x="214" y="56" width="132" height="44" rx="12" fill="var(--ink)"/><text x="280" y="83" text-anchor="middle" class="m w">a3f9e1…</text>
<circle class="tb pulse" cx="460" cy="92" r="58" fill="var(--soft)"/>
<path class="shack" d="M440 92 V72 a20 20 0 0 1 40 0 V92" stroke="var(--ink)" stroke-width="7" fill="none"/>
<rect x="424" y="88" width="72" height="54" rx="10" fill="var(--accent)"/><circle cx="460" cy="110" r="7" fill="#fff"/>`
```

Para otros temas, combina las mismas piezas. Por ejemplo:
- Negocio: barras `grow`, una moneda que hace `bob` y una flecha `flowl`.
- Personas: círculos de usuarios con `pop` y una burbuja de chat con `pulse`.
- Procesos: un engranaje con `spin` y una caja que entra con `fly`.
