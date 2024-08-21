All of the below are merely guidelines. If you are in doubt about something, ask :)

## File & folder structure

- Nest page-specific components & services within the page folder

## Components

### Creating components

Items with the 🤖 emoji happen automatically when using `ng generate component`.

- Delete auto-generated spec files unless they are meaningful
- 🤖 All components must be standalone
- 🤖 All components must use the "OnPush" change detection strategy, to support [zoneless change detection](https://angular.dev/guide/experimental/zoneless)
- 🤖 Do not create a (S)CSS file per component

### Guidelines for our components

- Keep custom components/CSS to a minimum.
  - Use [PrimeNG](https://primeng.org/) components whenever possible
    - A design might contain something that, with a few tweaks, could use a PrimeNG component instead of a custom one. Always prefer to push for and suggest those tweaks.
- Use [Tailwind](https://tailwindcss.com) utility classes instead of (s)css files
  - Follow the tailwind recommendations for [reusing styles](https://tailwindcss.com/docs/reusing-styles)
- Use the [new syntax for control flow](https://angular.dev/guide/templates/control-flow) rather than structural directives
  - ie. prefer @if and @for over NgIf and NgFor
- Do not abstract by default
  - ie. only pull out a component into a separate file when you are certain it will be re-used, or when you are trying to re-use it in a different component
- Make sure to use "start/end" instead of "left/right" in positioning/margin properties/classes
  - This increases support for RTL in the future
  - eg. `ms-0 ps-0` instead of `ml-0 pl-0`
