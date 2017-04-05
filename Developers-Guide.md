## Workflow
For those contributing, make sure you have forked this repo before you start working on it.  [Here](https://github.com/sevntu-checkstyle/sevntu.checkstyle/wiki/Development-workflow-with-Git:-Fork,-Branching,-Commits,-and-Pull-Request) is a good guide on that.

## Architecture
This project is intended to be as closely aligned with modern day JavaScript standards and conventions by leveraging as
much from the ES6 / ES7 language specification as it can.  The tools being used in the application are:

- [React][] - Component first UI library by Facebook.  This project will leverage [JSX].
- [Redux][] - [Flux][] inspired state-management library
- [Webpack][]  Module bundler and build tool
- [TypeScript][] - Super set of JavaScript, providing type support and more
- [NPM Scripts][] - exposed "userland" tasks through NPM
- [Jest][] and [Enzyme][] - unit testing framework and React testing utility library

[React]: https://facebook.github.io/react/
[JSX]: https://facebook.github.io/react/docs/jsx-in-depth.html
[Webpack]: https://webpack.github.io/
[Flux]: https://facebook.github.io/flux/
[Redux]: https://github.com/reactjs/redux
[TypeScript]: https://www.typescriptlang.org/
[NPM Scripts]: https://docs.npmjs.com/misc/scripts
[Jest]: https://facebook.github.io/jest/
[Enzyme]: http://airbnb.io/enzyme/

## Project Layout
The _src_ directory contains all relevant source code needed to run the app
- _index.tsx_ - main entry point into the application
- _components/_ - reusable (generally non "state" derived) UI component classes
- _services/_ - classes for interacting with 3rd party APIs or other non UI related functionality
- _stores/_ - Redux reducers
- _views/_ - stateful UI component classes wired up to react-router

## Tasks
#### Running the app
`yarn run serve`

#### Local Development
`yarn run develop`

You can run the app from `localhost:4567`

#### Testing
`yarn run test`

For local development, you can enable file watching like so
`yarn run test -- --watch`

### Snapshot Testing
[Snapshot testing](https://facebook.github.io/jest/docs/snapshot-testing.html) will be implemented for certain components that are very DMO heavy with lots of permutations, like the `RepositoriesTable` component.

To update a snapshot, use this command

`./node_modules/.bin/jest --config ./jest.config.json --updateSnapshot`

**Note: For development, it is recommended to use an IDE like [Webstorm][], and install React / JSX plugins, as well
as setting any JavaScript language version settings to recognize ES6 or JSX syntax.**

[Webstorm]: https://www.jetbrains.com/webstorm/