Everything in this page is optional. You can ignore these recommendations, but you will not have the best experience.

## Dependencies

- Git

## IDE

The recommended IDE is VSCode.

### Extensions

VSCode will recommend you to install these extensions:

- **ESLint (`dbaeumer.vscode-eslint`):** Shows you mistakes in the JS/TS code.
- **Stylelint (`stylelint.vscode-stylelint`):** Shows you warnings for non-standard CSS and bad formatting
- **Code spell checker (`streetsidesoftware.code-spell-checker`):** Shows code typos
- **SVG preview (`SimonSiefke.svg-preview`):** Makes it easier to edit icons

> **Note: Pull requests with serious errors (e.g. cannot compile) won't be accepted.**  
> **Note: Warnings will decrease the chance of the pull request from being accepted.**

### Debugging

- There is a task named `Start React app without browser`. To open it, press <kbd>Ctrl/Cmd</kbd>+<kbd>P</kbd> and type `task `. The list of tasks will be opened.

  *Hint: you can split the terminals by selecting the primary terminal and drag-dropping the task to the right. You can also resize them.*
- You can either open `localhost:3000` in a browser and use developer tools, or press <kbd>F5</kbd> to open a new browser window and attach the debugger.

## Browser

- Development work is primarily done on Chromium (*Not Chromium itself, but a Chromium-based browser*). Occasionally a test will be done with Firefox.
- You can use the developer tools, but for things other than HTML/CSS/React/Redux inspections, it is recommended to use the VSCode debugger and React hot-reload.

### Extensions

#### React developer tools

This extension allows you to inspect React components and edit their props/state. (You cannot manually edit component tree)

**Note: Component names will become ambiguous if a production build is inspected.**

##### Component filters

You can simplify component tree and hide unnecessary components (e.g. DOM components, `Provider`, etc.) by creating these filters in Devtools -> ⚛ Components -> ⚙ -> Components -> 'Hide components when...'

- `type` equals `host (e.g. <div>)`
- `name` matches `^(Provider|ReactRedux\.Provider)`
- `hoc` (_I have no idea what this means, but it removes some unnecessary items from component tree._)

#### Redux developer tools.

With this extension you can inspect some Redux stores inside the app (not all of them)