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
- _stores/_ - Redux store / reducers
- _views/_ - stateful UI component classes wired up to react-router

## Application Design
State in this application is managed through the interaction of the following three "actors"
1. **GitHub Service** - This service interacts with the GitHub API directly and models the response data into a more application friendly format (eg. additional meta data, consistent property formatting etc).  Aside from `BootstrapComponent`, the application should never have to interact with this service directly.
1. **GitHub Store** - A Redux store for higher order data returned from the GitHub API service and what the application should `connect` to if state is needed for a given component
1. **BootstrapComponent** - This is the principal "startup" component of the application and is mounted on application load and triggers the initial requests to fetch data from the GitHub API service.  It also exposes any callback methods that components may need to continue fetching more data (eg. "Load More" functionality)

Essentially, state all boils down to collections around these three primitive entity types defined with TypeScript interfaces:
- User: details about the current user
- Repository: information about a repository like issue and pull request count, issues array, etc
- Issue: information about an issue.  Two important notes here: The GitHub API considers a PR to be a property of an issue (eg. a PR is just a kind of issue), and so for convenience distinction is made at the repository entity level.  Issue information requires an API call of its own, so for that reasons issues need to be mapped to repos by the application (which happen in the `BootstrapComponent` for now)

In some cases there are "higher-order" interfaces to better define collections + meta-data, like the `RepositoriesInterface`.

> Developer's Note: Since the GitHub API Service manages all data coming out of the GitHub API and models that, all interfaces are managed in that file.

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
[Snapshot testing](https://facebook.github.io/jest/docs/snapshot-testing.html) will be implemented for certain components that are very DOM heavy with lots of permutations, like the `RepositoriesTable` component.

To update a snapshot, use this command

`./node_modules/.bin/jest --config ./jest.config.json --updateSnapshot`

**Note: For development, it is recommended to use an IDE like [Webstorm][], and install React / JSX plugins, as well
as setting any JavaScript language version settings to recognize ES6 or JSX syntax.**

[Webstorm]: https://www.jetbrains.com/webstorm/