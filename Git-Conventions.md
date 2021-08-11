## Contents
* [Branches](#branches)
* [Pull Requests](#pull-requests)

---

### Branches
1. Create branches with your name prefixed to show you are the owner of that branch, i.e. `liam-h/ship-controls`

2. Branches use lowercase characters with dashes separating words.

3. Rebase your branch to keep up to date with changes, do not merge! In [GitHub Desktop](https://desktop.github.com/) it's as easy as selecting your branch and pressing `Branch / Rebase current branch` and then selecting the branch you want to be up to date with. Once you have rebased and confirmed your project is working press push in GitHub Desktop to update your remote branch. Do not make any changes until you have rebased and pushed completely!

---

### Pull Requests
1. To create a Pull Request
    - In the GitHub Website navigate to the `Pull Request` section and click `New Pull Request`, you can also see existing Pull Requests here.

    or

    - In GitHub Desktop select the branch you want to create a Pull Request from. Then either use the option `Branch / Create pull request` or press `Ctrl + R`. This will open the GitHub Website with the branch information for the Pull Request filled out.

2. Writing a good Pull Request
     - Your PR (Pull Request) needs a good description of its changes so anyone at a glance can understand how your PR changes the games assets or behaviour.

     - Explain what you changed and how you can prove it's ready to be merged into master (i.e. runs without obvious errors or warnings)

     - Follow the default template style.

3. Merging in a Pull Request
     - Pull Requests cannot be merged until a reviewer (GitHub will not let you review your own PR) or multiple reviewers check off your work and agree that merging it into master will not cause any issues or regressions with the game.

     - The branch being merged cannot break or cause backwards progress to the `main` branch, the `main` branch should always be a functioning version of the game and no changes should be merged in which make the game unplayable.

     - The branch being merged should have no errors or warnings, including Unity warnings such as uninitialized variables. Make the If a warning should be actually ignored highlight the code with the carrot and open the Quick Actions panel with `Ctrl + .` or `right click / Quick Actions`. Then select `Suppress or Configure Issues / Suppress [Warning Code] / In Source` to hide that warning for a section of the file.

4. Once a Pull Request is complete the branch will be automatically deleted from the remote server, make sure to delete your old branches on your local computer with the option `Branch / Delete...` or `Ctrl + Shift + D`