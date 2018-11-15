If for any reason, npm is down or unable to publish to npm, you can use the following steps to upload to github to use the version of code that you want.

```bash
# Checkout from your feature branch into a temp throwaway branch
# Because we don't merge distribution files to master
git checkout -b <feature>_publish

# Create a build of your code
yarn build

# Stage the dist files
git add dist -f

# Commit the dist files
git commit -m "Add dist files" --no-verify

# Push the branch to github
git push origin <feature>_publish
```

Then go to the package.json of the repo where you are using pebble
```bash
yarn add https://github.com/ritz078/pebble#<feature>_publish
```

Replace `<feature>` in all the above commands with the feature branch name that you are working on.