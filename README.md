# Node.js CI Exercise

A minimal Node.js exercise that tests a greeting function with built-in assertions and runs checks through GitHub Actions.

The small codebase makes the CI contract explicit: server.js exports greet, test.js checks its output, and package.json exposes npm test.

## Start reading

- [`server.js`](server.js)
- [`test.js`](test.js)

## Development

Use Node.js and npm compatible with the versions recorded in the package manifest and lockfile. Each package is installed from its own directory.

The dependency manifest is [`package.json`](package.json). It does not define a complete development-server command. Install dependencies with `npm install` from its directory, then inspect the source entry point and configuration.
