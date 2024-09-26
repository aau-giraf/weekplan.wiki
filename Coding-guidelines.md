## Naming conventions
* Files: snakecase
* Component: PascalCase
* Types: PascalCase
* Function: camelCase
* Variables: camelCase
* Event handlers: camelCase (prefix with handle, example handleClick)
* Constants: Constant case (Allcaps with underscore)

## ESLint for Code Quality and Consistency
ESLint is a widely-used linting tool that helps identify and fix problems in JavaScript. It can automatically enforce coding conventions, catch potential bugs, and improve the overall code quality. Using ESLint in a React project ensures consistent syntax, structure, and best practices across the team.

If you use Visual Studio Code, the [ESlint extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) can provide inline suggestions. If you use a IDE like WebStorm this should work out of the box. However, it might be necessary to run the command `npm run lint` to active it. 

If any of the enforced rules seem inappropriate or insufficient, please bring it up for discussion (or a pull request maybe), changes can be made in the .eslintrc.js file.

## React's coding guidelines
Finally all the code should comply with React's own [coding guidelines](https://react.dev/reference/rules).