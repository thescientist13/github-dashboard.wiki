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

## Application Design
### GitHub API Service ("backend")
The application uses the GitHub API to interact with the GitHub API and define certain entities to represent the objects returned from the GitHub API.  

These are **private** (internal) interface to the service, like directly modeling specific API responses, and then just public ones intended to be used by the application

####  
- Headers: part of an API response, are used to check if there are more repos to load from the API, due to 30 count rate limit
- User: user details about the current user
- Repository: information about a repository like issue and pull request count, issues, etc
- Issue: information about an issue.  The GitHub API considers a PR to be a property of an issue

> Developer Note: All GitHub collections are arrays, i.e. `Array<GitHubUserInterface>`

The following interfaces (`exports`) are exposed to ensure an application friendly contract for the application to use in the store and components.  Aside from the `Bootstrap` component, the application's components should deal only with the store.  The **public** (application) facing entities for the store are:
- User:
- Repositories: By default and by design of the GitHub API, issues have to be requested separately by the application.
- Issues (for a repository): This is public only because issues have to be fetched independently of repositories, so this interface needs be made public

## GitHub Store
The GitHub store should be used to manage data from the GitHub API.  This needs to be handled by the application at this point.

### Bootstrap Component
The Bootstrap component is in charge of pull data from the GitHub API (like repositories and issues) and adding that to the store.  The application is only allowed to talk to the store.

>>> Developer Note: The GitHub API has a seperate issues API, so that's why issues need to be fetched independently, and in 30 count increments.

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