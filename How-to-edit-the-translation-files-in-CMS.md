Please follow the following steps while making changes in the [footlight-app](https://github.com/culturecreates/footlight-app) repository from github :
1. **Navigate to the footlight-app repository** :  Make sure you are in [develop](https://github.com/culturecreates/footlight-app/tree/develop) branch.
2. **Locate the translation files** : 
        In the repository, navigate to the file tree to find the translation file. It is located in the directory like src/locales/en and src/locales/fr.
        Click on the translation file (translationEn.json or translationFr.json) to open it.

3. **Edit the Translation File** :
        Click the pencil icon (🖉) in the top-right corner of the file view to edit the file.
        Make the necessary changes to the translation strings. Ensure that the changes follow the correct format and syntax.

4. **Commit Your Changes** : 
        Once you have made the necessary changes, scroll down to the bottom of the page.
        In the "Commit changes" section, enter a meaningful commit message describing the changes you made. Please refer this [section](https://github.com/culturecreates/footlight-app?tab=readme-ov-file#commit-format) for the commit message.
        Choose the option "Create a new branch for this commit and start a pull request".
        Enter a branch name.The branch name should have a prefix :"feature", "hotfix", "task", "bugfix" followed by the "/issue-#issue- 
        number".
        Eg : feature/issue-100 or bugfix/issue-120 or task/issue-100".In this case you may use task/issue-#issue-number while creating a branch.
        Any user is disallowed from creating branch names which includes "master", "develop", "staging", "main".
        Click the "Propose changes" button.

5. **Raise a Pull Request** :
        After proposing the changes, you will be redirected to the "Open a pull request" page.
        Review the changes to ensure everything is correct.
        Enter a title and description for the pull request. For example:
        Title: "Update French Translations" , 
        Description: "This PR updates the French translation strings to improve clarity and accuracy."
        Try to copy/paste the issue link in the description or mention the issue from the development section in the bottom right corner.
        Click the "Create pull request" button.

6. **Preview Changes using AWS Amplify** : 
        Once the pull request is created, AWS Amplify will automatically create a preview environment for the branch.
        Look for the AWS Amplify comment in the pull request that provides a link to the preview environment.
        Click the link to view the changes in a live environment and ensure everything is working as expected.

7. **Notify Reviewers** : 
        Optionally, you can notify the relevant reviewers by tagging them in the pull request description or comments.
        Wait for the reviewers to review your changes. They may request additional changes or approve the pull request.

8. **Merge the Pull Request** : 
        Once your pull request is approved, a maintainer of the repository will merge it into the develop branch.



