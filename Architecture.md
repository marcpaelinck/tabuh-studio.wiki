## Libraries
These are the main libraries[^1] used for the development of Tabuh Studio:
* [Vite](https://vite.dev/) - Build tool and development server.
* [React](https://react.dev/) - Library for component-based creation of user interfaces.
* [TailwindCSS](https://tailwindcss.com/) - CSS framework that enables in-code formatting.
* [Tone.js](https://tonejs.github.io/) - Web Audio framework for creating interactive music in the browser.
* [TypeScript](https://www.typescriptlang.org/) - Provides typing facilities for JavaScript.

# Global structure
Modules are grouped in folders as follows:
- **components** - Definition of React Components.
- **hooks** - Definition of functions that have access to React features such as state variables. The callback functions for the sound and animation events can be found here.
- **models** - TypeScript type definitions.
- **config** - Constants and JSON structures. Should be stored in a database in the future.

[^1]: footnote 1