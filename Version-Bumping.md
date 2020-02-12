# Version bumping our docs
There's two parts to bumping our docs for patternfly.org, and a third to promote staging.patternfly.org to patternfly.org.

## 1. Bump the submodules
@redallen has written a script to help with this. 

1. Add an entry to the `packages/patternfly-4/static/versions.json` file using the recently promoted packages (or the latest prerelease for the time being):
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

Remember to remove the line `"latest": true,` from the previous version.

2. Run `node ./scripts/checkoutVersion.js [version-name]`. This should bump the submodules.
3. Verify the following:
 - `packages/patternfly-4/patternfly-next/package.json` has latest `@patternfly/patternfly` version
 - `packages/patternfly-4/patternfly-react/RELEASE-NOTES.md` has latest release notes. If it does not, `cd packages/patternfly-4/patternfly-react && git fetch && git merge origin/master`
 - `packages/patternfly-4/package.json` has latest `@patternfly/patternfly` version

## 2. Install correct packages, verify, and push to gatsby-theme-patternfly-org branches
1. Once the submodules are correct, run `yarn install` to install the latest patternfly-next and patternfly-react dependencies.
2. Run `yarn develop:org` and fix any problems that may occur. It's okay if the problems are in patternfly-next or patternfly-react. You can `cd packages/patternfly-4/patternfly-{next,react}` and commit to fix them.
3. Push submodules to the gatsby-theme-patternfly-org branch. `cd packages/patternfly-4/patternfly-next && git push origin HEAD:gatsby-theme-patternfly-org` and `cd ../patternfly-react && git push origin HEAD:gatsby-theme-patternfly-org`
4. Push org changes to a branch and open a PR. Once merged, CircleCI will deploy it to staging.patternfly.org

## 3. Verify staging and promote
1. Verify staging.patternfly.org works and has latest release notes. Have patternfly-next and patternfly-react leads verify the changes from this milestone work on the site.
2. Login to AWS and copy the entire staging-patternfl-org bucket to patternfly-org. Once completed, invalidate the cache in Cloudfront for our patternfly-org distribution.
3. Verify the bucket link and patternfly.org works
4. Go home

## 