## Submit a PR to the patternfly-org and patternfly-design repos

After contributing an existing patternfly code example and snippet to your local patternfly-org fork/clone, add and commit your changes:

`git add . `

`git commit` 
 
Then push them up to your patternfly-org fork/clone branch:

`git push origin [name-of-branch]` 

A pull request can then be opened for review in the [patternfly-org repo](https://github.com/patternfly/patternfly-org) that includes the newly created `code.md` file which is discussed in more detail on how to create [here](https://github.com/patternfly/patternfly-org/wiki/Contributing-Code-Examples#how-to-create-the-codemd-file). 

![pull-request](https://user-images.githubusercontent.com/20052391/37804953-80dbbaa0-2e0d-11e8-8395-4cc041f0e85d.png)

A separate PR in the [patternfly-design repo](https://github.com/patternfly/patternfly-design) will also need to be opened that includes changes to the `site.md` that assigns the `code_html` variable to the `code.md` path and to remove `code: false` if that was already present. This is discussed in more detail [here](https://github.com/patternfly/patternfly-org/wiki/Contributing-Code-Examples#how-to-display-the-codemd-file-locally).

**Note**: you may need to go back and change the `site.md` in the repos folder to how it was previously after commiting and finishing your review/testing or it can lead to errors with jekyll not finding the files if you create a new branch that doesn’t include the `code.md` you created previously. 

## Generating a staging link
These are the steps for generating a staging/dist link that can be included in your PR for patternfly-org which can make reviewing more accessible and flexible for the reviewers. 

* Create your branch `[original-branch-name]`, make your changes, `git add .` , `git commit`

* Create a copy of your original branch and name it with `-dist` at the end of it so it becomes: `[original-branch-name-dist]`

* Edit the `source/_includes/menu-node.html` file and add `/`so `{{ menuPage.name }}` becomes => `{{ menuPage.name }}/`

* In the terminal: `grunt serve --baseurl=/[your github account name]/patternfly-org/[original-branch-name-dist]/_site`

* Edit the `.gitignore` file and remove `_site` from it

* Add and commit changes

* `git push origin [original-branch-name-dist]`

* View at: `https://rawgit.com/[your github account name]/patternfly-org/[original-branch-name-dist]/_site/index.html`

_Credit: Xuebin Dong_