## Upgrade Process
To upgrade to a newer version of GitHub Dashboard, please execute the follow from the root of the cloned repository.
```bash
# get latest changes from GitHub
$ git checkout master
$ git pull origin master

# re-install dependencies
$ rm -rf node_modules/
$ yarn install

# start the app
$ npm run serve
```

Any other special instructions will be included within the release notes for a given release.
