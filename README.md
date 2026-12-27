# <span style="color:hsl(201,80%,58%)">learning-angular</span>

An empty Angular 22 project (as of 2026), as the Angular CLI creates it with `ng new`. It holds no
exercises yet: the page it shows is the CLI's welcome page. Use it as the place to try things out.

<a id="1--running-it"></a>
## 1. 🚀 <a name="h-01-running-it"><img src="images/icons/heading/README/01-running-it.svg" height="36" align="middle" alt="Running it"></a>

You need Node.js 26 or newer. The older lines 22 (from 22.22.3) and 24 (from 24.15) work too. Then, once:

```bash
npm install
```

After that:

<img src="images/tables/README/after-that.webp" width="700" alt="Table: What to do next (npm start, npm test, npm run build, npm run watch)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: What to do next -->
| Command         | What it does                                                                                     |
|-----------------|--------------------------------------------------------------------------------------------------|
| `npm start`     | serves the application on <http://localhost:4200> and reloads the page when you save a file      |
| `npm test`      | runs the tests with [Vitest](https://vitest.dev/), and again after each change                   |
| `npm run build` | writes the optimized application to `dist/`                                                      |
| `npm run watch` | builds without optimizing, and again after each change                                           |

</details>

These are short names for `ng serve`, `ng test` and `ng build`, defined in `package.json`. They use the Angular
CLI from `node_modules`, so you don't have to install it globally. For any other CLI command, put `npx` in front:

```bash
npx ng generate component my-component   # creates src/app/my-component with class, template, styles and test
```

There are no end-to-end tests. `ng e2e` only offers to install a tool for them, such as Playwright or Cypress.

<a id="2--how-the-page-gets-onto-the-screen"></a>
## 2. 🏗️ <a name="h-02-how-the-page-gets-onto-the-screen"><img src="images/icons/heading/README/02-how-the-page-gets-onto-the-screen.svg" height="36" align="middle" alt="How the page gets onto the screen"></a>

1. The browser loads `src/index.html`. Its body holds a single unknown tag, `<app-root>`.
2. `src/main.ts` starts Angular with two things: the first component, `App`, and the settings from
   `src/app/app.config.ts`.
3. `src/app/app.ts` declares that `App` belongs to the tag `app-root`. Angular puts the component's template,
   `src/app/app.html`, inside that tag.
4. The template shows `{{ title() }}`. `title` is a **signal**: a value that knows who reads it. When it changes,
   Angular updates the places that show it, and nothing else.
5. At the end of the template, `<router-outlet />` marks where the component for the current address goes. The list
   of addresses, `src/app/app.routes.ts`, is still empty, so nothing appears there.

<a id="3--making-it-yours"></a>
## 3. ✏️ <a name="h-03-making-it-yours"><img src="images/icons/heading/README/03-making-it-yours.svg" height="36" align="middle" alt="Making it yours"></a>

Delete everything in `src/app/app.html` except `<router-outlet />`, and write your own template. The test in
`src/app/app.spec.ts` looks for the heading "Hello, learning-angular", so change it together with the page.

The [Angular tutorials](https://angular.dev/tutorials) are a good next step, and the
[CLI reference](https://angular.dev/tools/cli) lists all commands.
