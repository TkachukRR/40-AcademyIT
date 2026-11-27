# Academy IT

![Preview](docs/preview.png)

Responsive HTML/SCSS markup for Academy IT, an online platform for learning the UX/UI design profession or improving your qualifications. The pages were built as ready-made markup for the Blazor framework, to grow into a full app with menus, filtering, user cabinets, purchases and pop-ups.

**Live demo:** https://academyuxui.netlify.app

## Pages

| Section | Pages |
|---|---|
| Home | [`index.html`](https://academyuxui.netlify.app), plus [`reels.html`](https://academyuxui.netlify.app/reels.html) |
| Read | [`read.html`](https://academyuxui.netlify.app/read.html) |
| Learn | [`learn.html`](https://academyuxui.netlify.app/learn.html), plus [`flashcard.html`](https://academyuxui.netlify.app/flashcard.html) |
| Practice | [`practice.html`](https://academyuxui.netlify.app/practice.html), plus [`weekly-challenges.html`](https://academyuxui.netlify.app/weekly-challenges.html) and [`mentorship-program.html`](https://academyuxui.netlify.app/mentorship-program.html) |
| Spheri | [`spheri.html`](https://academyuxui.netlify.app/spheri.html), plus [`spheri-flashcard.html`](https://academyuxui.netlify.app/spheri-flashcard.html) |
| Menu | [`sidebar.html`](https://academyuxui.netlify.app/sidebar.html) |
| Pop-ups | [`coins-confirmation.html`](https://academyuxui.netlify.app/coins-confirmation.html), [`enroll-confirmation.html`](https://academyuxui.netlify.app/enroll-confirmation.html), [`start-quiz.html`](https://academyuxui.netlify.app/start-quiz.html) |

## Features

- **Adaptive layout** for tablet and mobile, with breakpoints from 480px to 1024px.
- **Learning sections:** articles, books and daily reads; flashcards, quizzes, terms and webinars; bootcamps, portfolio, weekly challenges and mentorship.
- **Gamified elements:** coins, reels with reactions, and the Spheri dialog/issues screen.
- **Structured SCSS.** Shared variables, placeholders and elements (`sass/common/`), one folder of partials per page (`sass/pages/`), and a reusable pagination component.
- **Plain HTML and CSS, no JavaScript.** Ready to drop into Blazor components.
- **Compiled CSS** in regular and minified form, with source maps (`css/`).

## Tech stack

- HTML5
- SCSS (compiled to CSS)
- Adaptive web design (tablet + mobile)

## Getting started

No build tooling or package.json. Open `index.html` in a browser or serve the folder with any static server. To change the styles, edit `sass/` and compile it to `css/` with any Sass compiler.

## Project structure

```
├── *.html            # pages and pop-ups
├── components/       # reusable HTML (pagination)
├── sass/
│   ├── common/       # variables, placeholders, base elements
│   ├── components/   # pagination
│   ├── pages/        # entry file + partials per page
│   └── utils/        # helpers
├── css/              # compiled CSS (+ .min.css and source maps)
└── images/
```
