# Helpful guides

### Deploy to a local Node registry

Very useful to confirm your changes will release to NPM ok. This is necessary if your PR adds or remove dependencies. It's easy for a package to work ok in a local monorepo, but then be missing a dependency if it's installed standalone.

(Thank you to @ThomasG77 for [the original instructions](https://github.com/Turfjs/turf/issues/2229#issuecomment-991741754))

**In the first console**

Get code

`git clone https://github.com/Turfjs/turf.git`

`cd turf`

Create a local branch and switch to it. Call the branch something meaningful to your test e.g. v7.0.0-pr1234

`git checkout -b v7.0.0-pr1234`

Partly follow the release recipe (https://github.com/Turfjs/turf/blob/master/CONTRIBUTING.md#release)

yarn lerna version --no-push --no-commit-hooks v7.0.0-pr1234

**In a 2nd console**

In a new directory initialise and start a local registry using verdaccio

`npx verdaccio`

Do not kill the console as you need to leave the verdaccio server running.

**Back to the first console**

Create a new user in the empty verdaccio registry. Enter your username, password and email.

_Note for this to work I had to use node v18+. Node 16 would bomb out with ECONNREFUSED message._

`npm adduser --registry http://localhost:4873`

Login to local registry using the info you chose above

`npm login --registry http://localhost:4873`

Change registry url in lerna.json from `https://registry.npmjs.org` to `http://localhost:4873` and commit the change to your local branch, otherwise lerna will grumble that you have uncommitted changes.

`git add -u`

`git commit -m "Update registry for lerna local tests"`

Publish to local registry

`yarn lerna publish --ignore-scripts from-package`

Create a small test app, and install the new version from your local registry. For the example below, we're testing a change to turf-clusters-dbscan. Replace with whichever module you're testing.

`yarn add @turf/clusters-dbscan --registry http://localhost:4873`

Confirm installed version is v7.0.0-pr1234

`head node_modules/@turf/clusters-dbscan/package.json`

If your simple test app can be run with no "Cannot find module" errors, that's a good sign the standalone package installs all the dependencies it needs.