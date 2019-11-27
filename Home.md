Welcome to the patternfly-org wiki! This is a guide on how to get started with no prior `git` or `npm` experience.

Things to install:
1. [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
2. [NodeJS](https://nodejs.org/en/download/)
3. [Yarn](https://yarnpkg.com/lang/en/docs/install/#mac-stable) (this depends on `NodeJS` being installed first)
4. [Visual Studio Code](https://code.visualstudio.com/download)

Then fork and clone down the repo:

1. Click fork button in the top-right of https://github.com/patternfly/patternfly-org/
2. `git clone https://github.com/YOUR-USERNAME/patternfly-org.git`
3. `git submodule update --init`
4. `cd patternfly-org`
5. `git remote add upstream https://github.com/patternfly/patternfly-org.git`
6. `git fetch upstream`
7. `git checkout -b myNewBranch upstream/master`

Run the code locally:

1. `yarn install`
2. `yarn start:pf4`

To make content changes, edit Markdown files using a text editor, like Visual Studio Code. Once done, commit them:

1. `git add .`
2. `git commit -m "What I'm changing"`
3. `git push origin`
4. Open a PR using the link Github sends you!



