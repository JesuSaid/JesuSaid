# <picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/frontend-still.svg"><img src="./assets/frontend.svg" alt="Jesús Said · Frontend development"></picture>

<p align="center"><a href="./README.md">Español</a>　 /　 <b>English</b></p>

Hi! I'm **Jesús Said**. I learn frontend development through [Frontend Mentor](https://www.frontendmentor.io/) challenges. I open the design in **Penpot**, build it with **HTML, CSS and JavaScript**, then set the mouse aside to test it with a keyboard.

## Pick a level

Each card opens a live demo. Start anywhere.

<p align="center">
  <a href="https://jesusaid.github.io/testimonials-grid-section/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/grid-still.svg"><img width="49%" src="./assets/grid.svg" alt="Open demo 01 · Testimonial cards"></picture></a>
  <a href="https://jesusaid.github.io/Contact-form/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/form-still.svg"><img width="49%" src="./assets/form.svg" alt="Open demo 02 · Contact form"></picture></a><br>
  <a href="https://jesusaid.github.io/Newsletter-sign-up-with-success-message/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/news-still.svg"><img width="49%" src="./assets/news.svg" alt="Open demo 03 · Newsletter sign-up"></picture></a>
  <a href="https://jesusaid.github.io/JavaScript-Resumen/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/calc-still.svg"><img width="49%" src="./assets/calc.svg" alt="Open demo 04 · Calculator with history"></picture></a>
</p>

<details>
<summary><b>View the code and what I learned in each level</b></summary>

- **01 · [Testimonials](https://github.com/JesuSaid/testimonials-grid-section/blob/main/styles.css)** — I used CSS Grid to arrange five cards in three layouts without changing the HTML.
- **02 · [Contact form](https://github.com/JesuSaid/Contact-form/blob/main/script.js)** — Submit the empty form to see every error. Each message disappears as soon as you fix its field.
- **03 · [Newsletter](https://github.com/JesuSaid/Newsletter-sign-up-with-success-message/blob/main/script.js)** — I used `.focus()` to keep keyboard navigation predictable when the view changes.
- **04 · [Calculator](https://github.com/JesuSaid/JavaScript-Resumen/blob/main/calculadora.js)** — I saved the last ten calculations in `localStorage` so you can reuse a result even after reloading.

</details>

## Bonus round · Where did focus go?

You submit the form in level 03 and the confirmation appears. Press <kbd>Tab</kbd> once. **Where do you land?** Open your answer.

<details>
<summary><kbd>A</kbd>　The email field</summary>

Not yet. The form is hidden. Focus returns to the email field when you dismiss the confirmation.

</details>

<details>
<summary><kbd>B</kbd>　The dismiss button</summary>

<picture><source media="(prefers-reduced-motion: reduce)" srcset="./assets/bonus-still.svg"><img src="./assets/bonus.svg" width="290" alt="Bonus! An extra life for the cat."></picture>

**You got it!** When the confirmation appears, I move focus to its heading with `gratitudeTitle.focus()`. The button comes next in the tab order. Press <kbd>Enter</kbd> to return to the form.

</details>

<details>
<summary><kbd>C</kbd>　The confirmation heading</summary>

Close. The heading already has focus before you press <kbd>Tab</kbd>. With `tabindex="-1"`, I can focus it from JavaScript without adding it to the normal tab order.

</details>

[Try the challenge](https://jesusaid.github.io/Newsletter-sign-up-with-success-message/) with `hello@example.com` · [See the JavaScript](https://github.com/JesuSaid/Newsletter-sign-up-with-success-message/blob/main/script.js)

The demo simulates a subscription and sends no email.

## Learning log

In my [JavaScript notes](https://github.com/JesuSaid/JavaScript-Resumen#readme) (in Spanish), I explain what I learn with examples of my own. In level 04, I wanted a click on `=` and a press of <kbd>Enter</kbd> to produce the same result. I made both events call [`calcular()`](https://github.com/JesuSaid/JavaScript-Resumen/blob/main/calculadora.js).
