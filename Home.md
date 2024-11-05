## Releasing this
1. Create a release branch
   1. `git checkout main`
      * This little guy does not have a develop branch.
   2. `git pull` -- make sure your local main is up to date with the origin.
   3. `git checkout -b release/vX.Y.Z` -- where X.Y.Z is the semantic version number of your release.
   3. `nvm use`
   3. `npm ci`
   4. `npm version --git-tag-version=false X.Y.Z` -- note there is no `v` in the version number
   5. `git commit -am "Bumping package for vX.Y.Z"`
   6. `git push origin release/vX.Y.Z`
2. Maybe TODO: Do some testing here? However, the build & deployment to static does not actually go live. So release you need to test the production release, no matter if it got tested before. And if it has issues, then make ticket, fix and new version. (Which is kind of normal)
3. Merge the release branch back to main
   1. `git checkout main`
   2. `git merge release/v1.0.1 --no-ff -m "Merging vX.Y.Z"`
   3. `git push`
4. Build the release zip to upload to netstorage.
   1. Make a fresh clone of the repo to a temporary location and change into that directory.
   2. `git checkout main`
   3. `nvm use`
   3. `npm ci`
   4. `PUBLIC_PATH=/launchables/cis-slider/vX.Y.Z npm run build`
      * It is probably not necessary to set the PUBLIC_PATH here because the JS that we would inject should have everything, but lets make sure vX.Y.Z is set, because that will be the base path.
   5. `cd dist`
   6. `zip -r ../vX.Y.Z.zip .`
   7. `cd ..`
5. Upload the built zip to netstorage. This assumes you have the ability to access netstorage and know what cp codes and such are.
   1. `scp vX.Y.Z.zip ${NS_HOSTNAME}:/${CP_CODE}/cis-slider/vX.Y.Z.zip`
   2. `ssh static.cancer.gov cms`
   3. `az2z /${CP_CODE}/cis-slider/vX.Y.Z.zip`
6. View https://static.cancer.gov/launchables/cis-slider/vX.Y.Z/index.html to test the production build.
7. View page source and copy out the URL of the cis JS. The path should be something like `/launchables/cis-slider/vX.Y.Z/assets/cis-slider-${fingerprint}.js`
8. Update the Adobe Launch rule for injecting the slider with that url (including `https://static.cancer.gov`)
   