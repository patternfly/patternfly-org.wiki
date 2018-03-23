## Contribute Existing PatternFly Example and Code Snippet
Once patternfly-org is up and running, to contribute an existing patternfly example and code snippet to display on patternfly-org, a `code.md` file for that pattern must be created first. 

## How to create the code.md file
For example purposes, the pattern - [experimental features](https://rawgit.com/patternfly/patternfly/master-dist/dist/tests/experimental-features.html) will be used. Inside of `source/_includes/code/communication` is where the experimental-features folder should be manually created along with an associated `code.md` file. This should be the first step done for every new `code.md` file introduced in patternfly-org.

<img width="238" alt="screen shot 2018-03-21 at 4 35 53 pm" src="https://user-images.githubusercontent.com/20052391/37795768-d06807f8-2deb-11e8-8fe5-1c384ab75733.png">
<br/><br/>

Upon creating the pattern folder and associated `code.md` file, anything included inside of the `code.md` is what will be used to display on patternfly-org. Typically a `code.md` file includes: 

* Links to jump to an example if a pattern has more than one variation
* Title of the pattern
* Example with the jekyll include reference
* Reference markup which toggles the expand/collapse for the code snippet
* Prettyprint markup using the same include from the example reference

![code-md](https://user-images.githubusercontent.com/20052391/37796164-ff97b7e8-2dec-11e8-842b-b5ee47c10de0.png)

The same classes and html structure as shown in the image above can be used for consistency purposes across `code.md` files.

**Note**: the include syntax structure for the examples are `{% include widgets/{pattern-directory-name}/{html-file} %}`

The patternfly-org build uses the `repos/patternfly-core/tests/pages/_includes/widgets` directory and ports it over to the `_build/_includes/widgets directory` which is how patternfly-org is able to reference and include the html from [patternfly-core](https://github.com/patternfly/patternfly) into the code examples. 

So because of this, in patternfly-core there needs to be an html file available in the `tests/pages/_include/widgets` directory for the particular pattern that you are trying to include on patternfly-org, or an issue will need to be a filed and PR submitted to the patternfly-core repo.

## How to display the code.md file locally
After creating your `code.md` file, in order to see your changes locally on patternfly-org there will need to be some changes made in the patternfly-design repo. When running the patternfly-org build, a `repos` folder gets generated through a grunt task which essentially clones each patternfly repo’s master branch and makes a copy of it inside of patternfly-org for reference which is also how the html for each pattern from patternfly-core is able to be included in the code examples. 

**Note**: This generated folder may be hidden in some code editors, so check your editor settings. In order to test the changes made in the experimental features `code.md`, there will need to be some changes made inside of the `site.md` file of the patternfly-design repo. This can be done through the repos folder that gets generated from the build. 

For the experimental features example this path would be: `repos/patternfly-design/pattern-library/communication/experimental-features/site.md`

<img width="240" alt="screen shot 2018-03-21 at 5 22 02 pm" src="https://user-images.githubusercontent.com/20052391/37796548-ef798610-2ded-11e8-8d6c-ec920ff05a0d.png">
<br/><br/>

The `site.md` of the [patternfly-design repo](https://github.com/patternfly/patternfly-design) contains all relevant information and assigned markdown files for any given pattern which is then consumed and utilized by patternfly-org to display pattern information inside of the overview, design, and code tabs on the patternfly-org website. 

<img width="904" alt="screen shot 2018-03-21 at 5 29 03 pm" src="https://user-images.githubusercontent.com/20052391/37796727-51a55620-2dee-11e8-881e-ccb5f1616475.png">
<br/><br/>

Each `site.md` contains [jekyll YAML front matter](https://jekyllrb.com/docs/frontmatter/) which essentially is where predefined and custom variables are set and can be accessed in the layouts and pages where needed or used as includes. 

In some patternfly-design `site.md` files you may see the variable: `code: false` which just means that there is no code for that pattern, but since a code.md has been created for experimental features, it can now be linked to the `code_html` variable. 

**Note**: If there was a `code: false` variable present, this would need to be removed and replaced with `code_html` or the code tab on patternfly-org will be disabled and you will not be able to review your changes. 

As the picture above shows, the variable `code_html` should then be assigned to the path containing the `code.md` that was created earlier. For this example the path would be: `code/communication/experimental-features/code.md` 

Other variables you may come across:
* `impl_jquery` - link to patternfly test pages example if available
* `impl_angular` - link to angular patternfly example if available
* `impl_react` - link to patternfly react example if available
* `impl_ng` - link to patternfly ng example if available

Once the `code.md` file path is assigned to the `code_html` variable, it should now be reflected and can be reviewed/tested as the site detects the local changes and rebuilds. 

![features-ex](https://user-images.githubusercontent.com/20052391/37804206-a4a5a954-2e09-11e8-9e94-314d8f3eb383.png)

## Adding code examples that are full pages

Some patternfly components are full pages such as the login pages and others. The steps to add the code to patternfly-org are similar to what is documented previously with some variation. [Single Single On (SSO)](https://rawgit.com/patternfly/patternfly/master-dist/dist/tests/login-single-sign-on.html) will be used for this example. 

First step is creating a html file for SSO inside of `source/pattern-library/application-framework` In this example it is named: `login-single-sign-on.html` to match the naming convention in [patternfly-core](https://github.com/patternfly/patternfly/tree/master/tests/pages/_includes/widgets/framework/login-single-sign-on.html).

<img width="230" alt="screen shot 2018-03-21 at 7 15 21 pm" src="https://user-images.githubusercontent.com/20052391/37797462-4319d43a-2df0-11e8-9ee1-f4672f67e2b7.png">
<br/><br/>

This file will include the [jekyll YAML front matter](https://jekyllrb.com/docs/frontmatter/) and minimally include a:
* Title
* Author
* Layout

It will also contain an include that points to the path of the patternfly-core html file. In this example it points to: `widgets/framework/login-single-sign-on.html` which is the same path [here](https://github.com/patternfly/patternfly/tree/master/tests/pages/_includes/widgets/framework/login-single-sign-on.html) in patternfly-core.

**Note**: the [patternfly-core includes](https://github.com/patternfly/patternfly/tree/master/tests/pages/_includes/widgets) from the `tests/pages/_includes/widgets` directory are cloned and copied/ported over in the repos folder and site build which can then be used as includes on the patternfly-org site for the code examples. This can be noticed by looking inside of the `_build/_includes/widgets` directory in your code editor or looking at the `gruntfile.js`

<img width="545" alt="screen shot 2018-03-21 at 7 18 28 pm" src="https://user-images.githubusercontent.com/20052391/37797538-7dc9d4f4-2df0-11e8-8ea1-ee372fa4b7ec.png">
<br/><br/>

Some pages will need to include additional information such as showing/hiding submenus, icons, or javascript that the pattern is dependent on. For example the screenshot below has more variables in the front matter related to it. Essentially these html pages in pf-org are the same as the [tests/page](https://github.com/patternfly/patternfly/tree/master/tests/pages) html in patternfly-core so some may require additional front matter. 

<img width="714" alt="screen shot 2018-03-21 at 7 27 00 pm" src="https://user-images.githubusercontent.com/20052391/37797598-a7127316-2df0-11e8-894f-6cd2741bdd52.png">
<br/><br/>

A `code.md` should then be created for SSO in the `source/_includes/code/application-framework/single-sign-on` directory. **Note** to always create the folder (single-sign-on for this example) for the pattern in addition to the code.md file inside of it.

![iframe-code-md](https://user-images.githubusercontent.com/20052391/37797683-e07df814-2df0-11e8-8997-1e7c8d8404ff.png)
<br/><br/>

When adding code examples for those components that are full pages, it will be included a bit differently than the others. The general structure of the html is still the same but inside of the `<div class=”example-pf>`, there is now an [HTML iFrame](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe). This is used to typically embed another html page into a current page which is good for those code examples that are full pages that need to be displayed on patternfly-org.

For patternfly-org, it generally follows this structure path: 
`{{ site.baseurl }}/pattern-library/[pattern-folder]/[pattern-name]/[html-file]` (it points to the path of the html file created in the beginning steps). The width, height, scrolling, and seamless attributes are defined and included also as shown in the screenshot.

Under the iframe it should provide a link to the patternfly-core [test page](https://rawgit.com/patternfly/patternfly/master-dist/dist/tests/index.html) for the pattern to be viewed in its entirety. For this example it links to the SSO example on the test pages. The reference markup and pretty print include are still present as follows.

This can be viewed/tested by modifying the `site.md` file in the patternfly-design repos folder to include the `code.md` path as described in previous steps.