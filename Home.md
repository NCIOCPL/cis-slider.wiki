## Releasing this
1. Create a release branch
   1. `git checkout develop`
   2. `git pull` -- make sure your local develop is up to date with the origin.
   3. `git checkout -b release/vX.Y.Z` -- where X.Y.Z is the semantic version number of your release.
   3. `npm ci`
   4. `npm version --git-tag-version=false X.Y.Z` -- note there is no `v` in the version number
   5. `git commit -am "Bumping package for vX.Y.Z"`
   6. `git push`
2. ...