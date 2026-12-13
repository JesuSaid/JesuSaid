# <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/frontend-still.svg"><img src="./assets/frontend.svg" alt="Jesús Said · Frontend development. A dachshund by the computer at sunset."></picture>

<p align="center"><a href="./README.md">Español</a>　 /　 <b>English</b></p>

I'm **Jesús Said**, a frontend developer in training. I turn [Frontend Mentor](https://www.frontendmentor.io/) designs into interfaces with **HTML, CSS and JavaScript**. I care about making them work on small screens and keeping every step accessible by keyboard.

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://jesusaid.github.io/testimonials-grid-section/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/grid-still.svg"><img width="100%" src="./assets/grid.svg" alt="Open demo 01 · Testimonial cards"></picture></a>
      <p><strong><a href="https://github.com/JesuSaid/testimonials-grid-section/blob/main/README-en.md">Testimonials</a></strong><br>CSS Grid arranges five cards in three layouts with the same HTML.</p>
      <a href="https://jesusaid.github.io/testimonials-grid-section/">Demo</a> · <a href="https://github.com/JesuSaid/testimonials-grid-section/blob/main/styles.css">Code</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://jesusaid.github.io/Contact-form/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/form-still.svg"><img width="100%" src="./assets/form.svg" alt="Open demo 02 · Contact form"></picture></a>
      <p><strong><a href="https://github.com/JesuSaid/Contact-form/blob/main/README-en.md">Contact form</a></strong><br>Each error is linked to a field and disappears once you fix it.</p>
      <a href="https://jesusaid.github.io/Contact-form/">Demo</a> · <a href="https://github.com/JesuSaid/Contact-form/blob/main/script.js">Code</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://jesusaid.github.io/Newsletter-sign-up-with-success-message/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/news-still.svg"><img width="100%" src="./assets/news.svg" alt="Open demo 03 · Newsletter sign-up"></picture></a>
      <p><strong><a href="https://github.com/JesuSaid/Newsletter-sign-up-with-success-message/blob/main/README-en.md">Newsletter sign-up</a></strong><br>Focus moves to the confirmation and back to the email field on dismissal.</p>
      <a href="https://jesusaid.github.io/Newsletter-sign-up-with-success-message/">Demo</a> · <a href="https://github.com/JesuSaid/Newsletter-sign-up-with-success-message/blob/main/script.js">Code</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://jesusaid.github.io/JavaScript-Resumen/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/calc-still.svg"><img width="100%" src="./assets/calc.svg" alt="Open demo 04 · Calculator with history"></picture></a>
      <p><strong><a href="https://github.com/JesuSaid/JavaScript-Resumen#readme">Calculator with history</a></strong><br>The last ten calculations persist in <code>localStorage</code> across reloads.</p>
      <a href="https://jesusaid.github.io/JavaScript-Resumen/">Demo</a> · <a href="https://github.com/JesuSaid/JavaScript-Resumen/blob/main/calculadora.js">Code</a>
    </td>
  </tr>
</table>

*Both forms simulate submission in the browser.*

## How I work

- **From design to code.** I review typography, colors and spacing in Penpot. I start with the mobile layout and use Flexbox and Grid to adapt it to wider screens. [Layout decisions](https://github.com/JesuSaid/testimonials-grid-section/blob/main/README-en.md#implementation)
- **Interface testing.** I checked keyboard navigation in the contact form, tested widths from 320 to 1440 px and tried 200% and 400% zoom. [Testing and scope](https://github.com/JesuSaid/Contact-form/blob/main/README-en.md#testing-and-scope)
- **Version control.** I use separate Git commits for markup, styles, validation and accessibility changes. I publish demos on GitHub Pages. [Contact form commit history](https://github.com/JesuSaid/Contact-form/commits/main/)

## A bug I fixed

The contact form accepted a name made up entirely of spaces. The field had the `required` attribute, but the browser counted spaces as input. I now validate the first name, last name and message with `trim()`. This catches whitespace-only values while preserving what the person typed.

[See the fix on GitHub](https://github.com/JesuSaid/Contact-form/commit/93d2d89619a6adb740b0148d3e413593a8215d4f) · [Try the form](https://jesusaid.github.io/Contact-form/)

## Learning notes

In my [JavaScript notes](https://github.com/JesuSaid/JavaScript-Resumen#readme) (in Spanish), I explain functions, asynchronous programming and DOM events with examples of my own. In the calculator, both clicking `=` and pressing <kbd>Enter</kbd> call the same function, [`calcular()`](https://github.com/JesuSaid/JavaScript-Resumen/blob/main/calculadora.js).

<details>
<summary><b>Bonus round · What happens if you press Tab after signing up?</b></summary>

In the [newsletter demo](https://jesusaid.github.io/Newsletter-sign-up-with-success-message/), type `hello@example.com` and press <kbd>Enter</kbd>. Focus moves to the confirmation heading. Press <kbd>Tab</kbd> once to reach the dismiss button. Press <kbd>Enter</kbd> to return to the email field.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/bonus-still.svg"><img src="./assets/bonus.svg" width="290" alt="Bonus! An extra life for the dachshund."></picture>

[See how I managed focus in JavaScript](https://github.com/JesuSaid/Newsletter-sign-up-with-success-message/blob/main/script.js)

</details>
