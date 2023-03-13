## Nala Automation Structure

In a general sense, the Nala project's goal was to provide a solution that developers could understand quickly with an as little amount of overhead as possible.  To this end, dependencies for the project are minimal as well as file configuration and test setup.

When you first install Playwright and check out Nala out-of-the-box configurations are already set up to quickly get going with development.  For further discussion on configuration options and definitions, you can see [Playwright's documentation](https://playwright.dev/docs/test-configuration).

The overall folder structure is as follows with configuration files for Playwright and IDE extensions below:

```
\nala
  ┣━ \envs 
  ┣━ \features
  ┣━ \selectors
  ┣━ \tests
  ┗━ \utils
``` 

The following sections will explain each.

### Environments

Nala handles environments for different domain path testing by the use of the envs.js file.  All site environment domains that need to be tested across different test files should be housed under the /envs/envs.js file.  Each environment should have a 'tag' label and then the environment to be tested listed, for example:

```
'@milo': 'https://main--milo--adobecom.hlx.live',
'@milo_prod': 'https://milo.adobe.com/',
```

Additional environment domains should be added as needed to this file.  Full page paths are **NOT** to be housed in the envs.js file but instead will be housed in the features directory for the respective block spec file.

As a word of caution, it is **best practice to NOT** use 'hlx.page' domain URLs for environments running in the production CI since these URLs are not cached and will come with heavy resource usage against the Franklin services. 'hlx.live' URLs are best conceived as staging domains and should be used for all testing outside of production tests.  Test development for blocks currently under development can use the 'hlx.page' domain URL temporarily but must be removed before merging a test into the production CI.
  
### Features/Specs

The features directory contains different spec.js files for each feature or block (blocks are what authoring teams use to create separate pieces of content on a webpage) that may be used across a site.  Feature spec files define what you are testing, where you are testing it and how would like your test to be filtered for execution(s). The spec will contain a test title (generally the block name), URL paths where the block will be tested, the environment tag(s) that should be used in conjunction with the page paths, and the overall test tags that could be used to filter which tests to run.

For example, I have a Marquee block that has different features to it that need to be tested.  Maybe the Marquee I'm testing is a large variant of the marquee that has a button on it.  So to set up my feature spec file I would do something like this:

```
module.exports = {
  name: 'Marquee',
  features: [
    {
      name: '@marquee',
      path: '/test/features/blocks/marquee',
      envs: '@milo @milo_prod',
      tags: '@marquee-large @large-button',
    },
  ],
};
```

The important parts are under the features array, aptly "name, path, envs, and tags". The name will be used as the title of the different test execution(s), but also can be used to filter which test to execute (you can have multiple lists of features that use the same tag see the README for Nala [here](https://github.com/adobecom/nala/blob/main/README.md#advanced-use)). 

The "path" should be the relative URL of the webpage you plan on testing the said feature on.  Paths can also be an array list of URLs comma-delimited.

The "envs" should be a space-delimited list of all the environment domains you would like the said path(s) to be tested on. This is where the envs/envs.js file label tags for your environments get used to create the full path URLs for your test(s).  Make sure your environment label tags are defined and listed in the envs.js file as shown in the previous section.

Lastly, you have the "tags", these should be a space-delimited list of all the different test filters (see here for [Playwright test tagging documentation](https://playwright.dev/docs/test-annotations#tag-tests)) you would like to provide for test runner execution.  For example, maybe I want to test all buttons across my site and not just the ones in a marquee, I could have multiple tests that use the tag '@button'.

Tags definitions:
   
*    Test Types      : @smoke, @regression etc.
*    Features        : @georouting, @ims-login, @analytics etc.
*    Sections/Module : @column, @carousel 
*    Test or Spec ID : @Jira_Id or @TestRail_Id
*    Environment     : @milo_live, @blog_live etc.

Tag Format & Examples :
```
Format: [<@test_type(s)> <@feature(s)> <@section/module> <@JIRA_ID / TestRail_ID> ]

Examples:
* @smoke @regression @modal @bacom_live @MWPW-126763
* @smoke @georouting @milo_live blog_live @bacom_live @MWPW-126763

```


### Selectors

For a specific feature spec file, there should be a coinciding selectors.js file.  The selectors file is a way to tokenize page element selectors. The file includes a tag label and its string value for the CSS selector, XPath, text, etc desired to find specific elements on the page for the test. Below is an example of a selector file that uses class names to find different elements on a webpage that has a modal.  

```
module.exports = {
  '@dialog': '.dialog-modal',
  '@close-button': '.dialog-close',
  '@curtain': '.modal-curtain',
};
```

Playwright uses various [Locators](https://playwright.dev/docs/locators) to find elements on a page.  The tag/value pairs in your selectors file will be used for these locators.

### Tests

Now you are ready to create a test file. This is where all the testing logic for the given test case(s) is added. The test file is where you pull in the selectors file(s) and feature spec file. The feature spec file will be parsed to create an array of test names and paths to be iterated over for the different test cases against the block or feature under test. 

A test file can have a grouping of test cases or be a single test. Locator methods are used to find elements on the page that are needed for the test case by using the selectors from the selector file(s), and assertions/expectations are then made for the different use cases by using the "expect" library.  

You rarely test full pages with Nala like in many other test frameworks that are based on Selenium that require page class files. Instead, tests are made for Milo-based blocks that are used on multiple pages. 

All tests are written in JavaScript, even though Playwright supports different languages for development.

Here is an example test file in Playwright:

```
import { test, expect } = require('@playwright/test');

test('get started link', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Click the get started link.
  await page.getByRole('link', { name: 'Get started' }).click();

  // Expects the URL to contain intro.
  await expect(page).toHaveURL(/.*intro/);
});
```

### Utils and Parse.js

The Utils directory houses special scripts and methods used for Nala's CI/CD infrastructure needs such as reporting.  The Parse.js script, found under the features directory, is a utility to break specs into different ways that can be run. All of the different ways can then be iterated within your test file.

That's it for Nala automation infrastructure, just remember every block or feature that needs to be tested will always have three files a feature file spec, a selectors file, and a test file. In the next sections, we will help you set up your environment for development, and then run through the creation of a simple test.

#### Continue to [Setting up your development environment](IDE-Setup)