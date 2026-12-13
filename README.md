# <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/frontend-still.svg"><img src="./assets/frontend.svg" alt="Jesús Said · Desarrollo frontend"></picture>

<p align="center"><b>Español</b>　 /　 <a href="./README-en.md">English</a></p>

¡Hola! Soy **Jesús Said**. Aprendo frontend con los retos de [Frontend Mentor](https://www.frontendmentor.io/). Abro el diseño en **Penpot**, lo construyo con **HTML, CSS y JavaScript** y después dejo el mouse a un lado para probarlo con el teclado.

## Elige un nivel

Cada tarjeta abre una demo. Puedes empezar por donde quieras.

<p align="center">
  <a href="https://jesusaid.github.io/testimonials-grid-section/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/grid-still.svg"><img width="49%" src="./assets/grid.svg" alt="Abrir demo 01 · Tarjetas de testimonios"></picture></a>
  <a href="https://jesusaid.github.io/Contact-form/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/form-still.svg"><img width="49%" src="./assets/form.svg" alt="Abrir demo 02 · Formulario de contacto"></picture></a><br>
  <a href="https://jesusaid.github.io/Newsletter-sign-up-with-success-message/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/news-still.svg"><img width="49%" src="./assets/news.svg" alt="Abrir demo 03 · Suscripción al boletín"></picture></a>
  <a href="https://jesusaid.github.io/JavaScript-Resumen/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/calc-still.svg"><img width="49%" src="./assets/calc.svg" alt="Abrir demo 04 · Calculadora con historial"></picture></a>
</p>

<details>
<summary><b>Ver el código y lo que aprendí en cada nivel</b></summary>

- **01 · [Testimonios](https://github.com/JesuSaid/testimonials-grid-section/blob/main/styles.css)** — Con CSS Grid distribuí cinco tarjetas de tres maneras sin cambiar el HTML.
- **02 · [Contacto](https://github.com/JesuSaid/Contact-form/blob/main/script.js)** — Al enviar el formulario vacío, aparecen todos los errores. Cada aviso desaparece en cuanto corriges su campo.
- **03 · [Suscripción](https://github.com/JesuSaid/Newsletter-sign-up-with-success-message/blob/main/script.js)** — Al cambiar de pantalla, usé `.focus()` para que puedas seguir navegando con el teclado.
- **04 · [Calculadora](https://github.com/JesuSaid/JavaScript-Resumen/blob/main/calculadora.js)** — Guardé las últimas diez operaciones en `localStorage` para reutilizar resultados incluso después de recargar la página.

</details>

## Reto extra · ¿Dónde quedó el foco?

En el nivel 03 envías el formulario y aparece la confirmación. Si pulsas <kbd>Tab</kbd> una vez, **¿a dónde llegas?** Abre tu respuesta.

<details>
<summary><kbd>A</kbd>　Al campo de correo</summary>

Todavía no. El formulario está oculto. El foco vuelve a ese campo cuando cierras la confirmación.

</details>

<details>
<summary><kbd>B</kbd>　Al botón para cerrar el mensaje</summary>

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/bonus-still.svg"><img src="./assets/bonus.svg" width="290" alt="¡Bonus! Una vida extra para el gato."></picture>

**¡Acertaste!** Al mostrar la confirmación, muevo el foco al título con `gratitudeTitle.focus()`. El botón es el siguiente elemento en el orden de navegación. Pulsa <kbd>Enter</kbd> para volver al formulario.

</details>

<details>
<summary><kbd>C</kbd>　Al título de la confirmación</summary>

Casi. El título ya tiene el foco antes de pulsar <kbd>Tab</kbd>. Con `tabindex="-1"` puedo enfocarlo desde JavaScript sin añadirlo al recorrido normal del teclado.

</details>

[Probar el reto](https://jesusaid.github.io/Newsletter-sign-up-with-success-message/) con `hola@example.com` · [Ver el JavaScript](https://github.com/JesuSaid/Newsletter-sign-up-with-success-message/blob/main/script.js)

La suscripción es una simulación y no envía correos.

## Bitácora de aprendizaje

En mis [apuntes de JavaScript](https://github.com/JesuSaid/JavaScript-Resumen#readme) explico lo que voy aprendiendo con ejemplos propios. En el nivel 04 me pregunté cómo hacer que un clic en `=` y la tecla <kbd>Enter</kbd> dieran el mismo resultado. Hice que ambos eventos llamaran a [`calcular()`](https://github.com/JesuSaid/JavaScript-Resumen/blob/main/calculadora.js).
