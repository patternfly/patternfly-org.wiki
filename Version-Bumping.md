@redallen has written a script to help with bumping the patternfly-next and patternfly-react versions for the documentation section of the website.

First, add an entry to the `packages/patternfly-4/static/versions.json` file:
```
{
  "name": "2019.07",
  "date": "2019-09-10",
  "latest": true,
  "versions": {
    "@patternfly/patternfly": "2.31.6",
    "@patternfly/react-charts": "4.7.9",
    "@patternfly/react-core": "3.104.0",
    "@patternfly/react-styles": "3.5.22",
    "@patternfly/react-table": "2.20.15",
    "@patternfly/react-tokens": "2.6.26",
    "@patternfly/react-topology": "2.8.34",
    "@patternfly/react-icons": "3.14.2",
    "@patternfly/react-virtualized-extension": "1.2.23",
    "@patternfly/react-inline-edit-extension": "2.11.35"
  }
},
```

Remove the line `  "latest": true,` from the previous version.

Next, cd into `packages/patternfly-4/` and run `node ./scripts/checkoutVersion.js [version-name]`.

Run `yarn develop` and check that the release notes are updated. Often React's is not. If it's not, [find the commit on Github](https://github.com/patternfly/patternfly-react/commits/master) that adds the release notes and `git checkout [commit-SHA1]` inside `packages/patternfly-4/_repos/patternfly-react`. Then run `yarn build` to make sure the whole site still builds, and that's it! Commit the submodules, push a PR, and you're done.