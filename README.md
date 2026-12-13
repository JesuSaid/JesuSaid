# <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/frontend-still.svg"><img src="./assets/frontend.svg" alt="Jesús Said · Desarrollo frontend. Un perrito salchicha junto a la computadora al atardecer."></picture>

<p align="center"><b>Español</b>　 /　 <a href="./README-en.md">English</a></p>

Soy **Jesús Said**, desarrollador frontend en formación. Convierto diseños de [Frontend Mentor](https://www.frontendmentor.io/) en interfaces con **HTML, CSS y JavaScript**. Me interesa que funcionen en pantallas pequeñas y que se puedan usar de principio a fin con el teclado.

## Proyectos destacados

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://jesusaid.github.io/testimonials-grid-section/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/grid-still.svg"><img width="100%" src="./assets/grid.svg" alt="Abrir demo 01 · Tarjetas de testimonios"></picture></a>
      <p><strong><a href="https://github.com/JesuSaid/testimonials-grid-section#readme">Testimonios</a></strong><br>Cinco tarjetas y tres diseños con CSS Grid sobre el mismo HTML.</p>
      <a href="https://jesusaid.github.io/testimonials-grid-section/">Demo</a> · <a href="https://github.com/JesuSaid/testimonials-grid-section/blob/main/styles.css">Código</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://jesusaid.github.io/Contact-form/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/form-still.svg"><img width="100%" src="./assets/form.svg" alt="Abrir demo 02 · Formulario de contacto"></picture></a>
      <p><strong><a href="https://github.com/JesuSaid/Contact-form#readme">Formulario de contacto</a></strong><br>Cada error se vincula a su campo y desaparece al corregirlo.</p>
      <a href="https://jesusaid.github.io/Contact-form/">Demo</a> · <a href="https://github.com/JesuSaid/Contact-form/blob/main/script.js">Código</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://jesusaid.github.io/Newsletter-sign-up-with-success-message/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/news-still.svg"><img width="100%" src="./assets/news.svg" alt="Abrir demo 03 · Suscripción al boletín"></picture></a>
      <p><strong><a href="https://github.com/JesuSaid/Newsletter-sign-up-with-success-message#readme">Suscripción al boletín</a></strong><br>El foco pasa a la confirmación y vuelve al correo al cerrarla.</p>
      <a href="https://jesusaid.github.io/Newsletter-sign-up-with-success-message/">Demo</a> · <a href="https://github.com/JesuSaid/Newsletter-sign-up-with-success-message/blob/main/script.js">Código</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://jesusaid.github.io/JavaScript-Resumen/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/calc-still.svg"><img width="100%" src="./assets/calc.svg" alt="Abrir demo 04 · Calculadora con historial"></picture></a>
      <p><strong><a href="https://github.com/JesuSaid/JavaScript-Resumen#readme">Calculadora con historial</a></strong><br>Las últimas diez operaciones se conservan en <code>localStorage</code>.</p>
      <a href="https://jesusaid.github.io/JavaScript-Resumen/">Demo</a> · <a href="https://github.com/JesuSaid/JavaScript-Resumen/blob/main/calculadora.js">Código</a>
    </td>
  </tr>
</table>

*Los dos formularios simulan el envío en el navegador.*

## Cómo trabajo

- **Del diseño al código.** En Penpot reviso tipografía, colores y espaciado. Empiezo por la vista móvil y uso Flexbox y Grid para adaptar la interfaz. [Mis decisiones de maquetación](https://github.com/JesuSaid/testimonials-grid-section/blob/main/FRONTEND-BEST-PRACTICES.md)
- **Pruebas de interfaz.** En el formulario de contacto comprobé la navegación con teclado, anchos de 320 a 1440 px y zoom al 200 % y 400 %. [Pruebas y alcance](https://github.com/JesuSaid/Contact-form#pruebas-y-alcance)
- **Control de versiones.** Separo los cambios de estructura, estilos, validación y accesibilidad en commits de Git. Publico las demos en GitHub Pages. [Historial del formulario](https://github.com/JesuSaid/Contact-form/commits/main/)

## Un error que corregí

El formulario de contacto aceptaba nombres compuestos solo por espacios. El campo tenía `required`, pero el navegador consideraba que ya contenía texto. Para validar el nombre, el apellido y el mensaje, usé `trim()` antes de comprobar si quedaba texto. Así conservo lo que escribió la persona mientras corrige el campo.

[Ver el cambio en GitHub](https://github.com/JesuSaid/Contact-form/commit/93d2d89619a6adb740b0148d3e413593a8215d4f) · [Probar el formulario](https://jesusaid.github.io/Contact-form/)

## Lo que voy aprendiendo

En mis [apuntes de JavaScript](https://github.com/JesuSaid/JavaScript-Resumen#readme) explico con ejemplos propios temas como funciones, asincronía y eventos del DOM. En la calculadora conecté el clic en `=` y la tecla <kbd>Enter</kbd> a la misma función, [`calcular()`](https://github.com/JesuSaid/JavaScript-Resumen/blob/main/calculadora.js).

<details>
<summary><b>Reto extra · ¿Qué pasa si pulsas Tab después de suscribirte?</b></summary>

En la [demo del boletín](https://jesusaid.github.io/Newsletter-sign-up-with-success-message/), escribe `hola@example.com` y pulsa <kbd>Enter</kbd>. El foco pasa al título de la confirmación. Con un solo <kbd>Tab</kbd> llegas al botón para cerrarla. Pulsa <kbd>Enter</kbd> y volverás al campo de correo.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/bonus-still.svg"><img src="./assets/bonus.svg" width="290" alt="¡Bonus! Una vida extra para el perrito salchicha."></picture>

[Ver cómo gestioné el foco en JavaScript](https://github.com/JesuSaid/Newsletter-sign-up-with-success-message/blob/main/script.js)

</details>
