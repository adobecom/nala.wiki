## Create a simple test

These instructions assume you have already checked out the Nala repository and have created a branch off of "main".  Or as stated before you can make a personal fork of the Nala repository as well.

### 1st Step add your environment

Open up your IDE of choice, though Playwright and Nala are best implemented with VSCode. Then open the /envs/envs.js file and add your site's environment to the module export if it hasn't already been added.  Make sure you label the environment with a unique name.  I've added my example of milo's hlx.live URL below as an example.

```
module.exports = {
  '@milo': 'https://main--milo--adobecom.hlx.live',
};
```

### 2nd Step add your Feature that will be tested

Find the /features directory and add your <feature>.spec.js 

#### Continue to [GitHub CI/CD Setup](GitHub-CI_CD)