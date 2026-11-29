# pastel-slides

Skill para Claude Code que genera presentaciones HTML autocontenidas estilo PPT horizontal (16:9) con colores pastel, Asap + JetBrains Mono, tarjetas redondeadas, un dibujo SVG animado por sección, íconos, entrada suave y navegación con teclado y botones. Sirve para exposiciones, clases, sustentaciones y repasos con preguntas que se revelan al clic.

![Portada](screenshots/mqtt-01-portada.png)

## Instalación

```powershell
git clone https://github.com/samuelbonifacio015/pastel-slides "$env:USERPROFILE\.claude\skills\pastel-slides"
```

Luego pídele a Claude algo como «hazme una presentación pastel sobre X» o «una sustentación por roles de mi proyecto».

## Contenido

| Ruta | Qué es |
|---|---|
| `SKILL.md` | Instrucciones del skill: flujo, estructura del `DECK`, tipos de diapositiva, criterios y verificación |
| `assets/template.html` | Plantilla con todo el diseño y el motor; se copia y se llena el bloque `DECK` |
| `references/illustrations.md` | Reglas de los dibujos SVG, catálogo de clases de animación y 7 ejemplos reales |
| `examples/MQTT-Exposicion.html` | Presentación de ejemplo generada con el skill |
| `screenshots/` | Capturas del ejemplo MQTT y de la presentación FullTank que originó el estilo |

## Tipos de diapositiva

`points` (explicación con pasos, tabla o tarjetas al lado) · `code` · `questions` (respuesta al clic) · `warnings` (tarjetas «Ojo») · `cards` · `html`. La plantilla es una base: paletas, distribución y tipos nuevos pueden variar manteniendo la identidad visual.

## Capturas

| | |
|---|---|
| ![](screenshots/fulltank-02-recorrido.png) | ![](screenshots/fulltank-03-codigo.png) |
| ![](screenshots/fulltank-04-ojo.png) | ![](screenshots/mqtt-05-preguntas.png) |
| ![](screenshots/mqtt-02-indice.png) | ![](screenshots/mqtt-03-puntos.png) |
| ![](screenshots/mqtt-04-codigo.png) | ![](screenshots/mqtt-06-cierre.png) |
