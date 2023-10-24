# Helpful guides

### Deploy to a local Node registry

Helpful to confirm your changes will release to NPM ok.

(Thank you to @ThomasG77 for [the original instructions](https://github.com/Turfjs/turf/issues/2229#issuecomment-991741754))

**In the first console**

Get code

`git clone https://github.com/Turfjs/turf.git`

`cd turf`

Create branch and switch to it (6.6.0 because at time of writing current version is 6.5.0)

`git checkout -b v6.6.0`

Partly follow the release recipe (https://github.com/Turfjs/turf/blob/master/CONTRIBUTING.md#release)

yarn lerna version --no-push --no-commit-hooks 6.6.0

**In a 2nd console**

In a new directory initialise and start a local registry using verdaccio

`npx verdaccio`

Do not kill the console as you need verdaccio running

**Back to the first console**

Create a new user in the empty verdaccio registry. Enter your username, password and email. _Note for this to work I had to use node v18+. Node 16 would bomb out with ECONNREFUSED message._

`npm adduser --registry http://localhost:4873`

Login to local registry using the info you chose above

`npm login --registry http://localhost:4873`

Change registry url in lerna.json from `https://registry.npmjs.org` to `http://localhost:4873` and commit the change to your local branch

`git add -u`

`git commit -m "Update registry for lerna local tests"`

Publish to local registry

`yarn lerna publish --ignore-scripts from-package`

Install new version from your local registry and you're done

yarn add @turf/turf --registry http://localhost:4873

Confirm installed version is 6.6.0

If global install, head $(npm root -g)/@turf/turf/package.json
If local install, head $(npm root)/@turf/turf/package.json or node -e "const turf_package_json = require.resolve('@turf/turf/package.json');console.log(turf_package_json)"
To get tgz files list you usually get infos from packages in the registry, do

curl "http://localhost:4873/-/verdaccio/packages" >| packages.json
Retrieve the tgz files

mkdir turf-standalone
cd turf-standalone
wget -i <(jq -r '.[].dist.tarball' ../packages.json)
If you want to install from the tgz files from the local registry, do

npm install -g *.tgz
