## Setting up your development environment

This project is developed in [Visual Studio Code](https://code.visualstudio.com/). Other IDEs (Integrated Development Environments) should work also.

### Plugins

The following VSCode plugins are recommended:

* [Stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint)
* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
* [EditorConfig for VS Code](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig)
* [Coverage Gutters](https://marketplace.visualstudio.com/items?itemName=ryanluker.vscode-coverage-gutters)
* [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

### Playwright Visual Studio Extension

Playwright integrates easily with Visual Studio via the extension. Follow the instructions [here](https://playwright.dev/docs/getting-started-vscode) to set it up. Outside of the extension/plugin integrations, all other setup steps follow the same standards for JavaScript and Node.js development within the out-of-the-box VSCode IDE provisions.

### Cloning the git repo to your local:

1. Fork the repo https://github.com/adobecom/nala or create a new feature branch on the nala repository after cloning the project from the “main” branch.

2. Go to your forked repo or the original “main” branch of the nala repository and copy the highlighted link.

![GitHub cloning repository](https://milo.adobe.com/wiki/test-automation/media_1a201a3c087ddd28e256221ee7e5151d594885f39.png?width=2000&format=webply&optimize=medium)

3. Go to the terminal and run the following command. Please make sure to use `$ cd command` to go to the folder where you want to clone the repo.

`$ git clone <copied link from above>`

4. If you forked the repository, set the upstream to the main project by running the below command, otherwise skip this step.

`$ git remote add upstream git@github.com:adobecom/nala.git`

5. Follow the README.md instructions provided from the code repository root directory.

### Raising a PR (pull request):

Whenever you want to merge some code from your fork to the main repo, please raise a PR and get it reviewed before merging. The same is for feature branches made off the “main” branch of the nala repository. Here are the steps to raise a PR:

1. Check-in your code to your forked repository or feature branch.

To add/update/delete a file in git, run following command

`$ git add <your file name>`

Note: You can get the exact file name to be entered here by executing `$ git status` command and it will give you the names of all the files changed.

2. After this commit your code with a comment

`$ git commit -m "<comment>"`

3. Then run the push command

`$ git push`

4. Now go to your forked repository or your feature branch and click on the "Pull Request" tab and click on the "New Pull Request" button on the right. You will [see](https://github.com/adobecom/nala/compare/) the comparison between the files you have changed and if there is any conflict in merging it with the main repository or branch. Please make sure before raising a PR that there are no conflicts. Once you verify this, click on the "Create Pull Request" button.

Your PR is raised now, and you can add reviewers to it.

### Best Practices for raising PR:
1. Please add a clear description of the PR.

2. Make different branches on your fork or the “main” branch for separate Jira tickets. Each PR should be associated with a Jira ticket, and the ticket link should be added to the PR summary.

#### Continue to [Create a Simple Test](Simple-Test-Demo)