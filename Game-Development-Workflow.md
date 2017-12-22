# IMPORTANT

This guide is outdated and pertains to GitKraken, we are using SourceTree. Please wait for an updated guide using SourceTree. Although the terminology is similar between the two, there may be small differences. Use this guide understanding that until it is updated.

# Workflow

Follow the workflow below to edit the project itself. It's important that you try to follow these steps as it attempts to minimize compatibility issues and promotes organization.

1. **Pull** | Before starting, make sure you have the latest changes in master branch downloaded. Do a Pull from the online repository on GitHub (this is called the "origin") and from the master branch. 

![How to pull from origin/master](https://i.gyazo.com/cbe5835eb64f6e10094a5be77bb7c3a6.gif)

If you want to pull from a different branch, the prompt that comes up after clicking Pull allows you to change the branch you'd like to pull. Please note that if you Pull, you must have Stashed or discarded any changes you've made locally, or commit them first. You will receive an error if you've any uncommitted changes that conflict with the changes you are trying to Pull.

If you don't care about changes you've made to certain files and would like to simply allow the online repository to overwrite your files, you can either discard each uncommitted change:

![Discard changes](https://i.gyazo.com/938b660a89c219df7c5e11ed5a54f526.png)

Or if you have many changes you'd like to overwrite, you can Stash them:

![Discard changes](https://i.gyazo.com/be2e0443c89b66881919fe0467897bdc.gif)

Afterwards, you can delete the stash by right clicking on the stash and click "Delete Stash...".

1. **Branch** | To Branch from master, make sure you have the master branch selected on the left side, and click "Branch". Type the name of the branch (one word description of what you're doing in that branch) and hit enter.

![Branching](https://i.gyazo.com/713dbe72eacd736a18b1a5dde4570993.gif)

This creates a branch in your local repository. Now you need to Push your new branch into the online repository.

2. **Push** | You should push your branch to the online repository by simply clicking Push in SourceTree. 

![Pushing](https://i.gyazo.com/f00221bb69d7b21f26815e1f658ef722.gif)

If you head over to the GitHub repository, you can confirm this was successfully pushed by checking our branches page:

![Result of a Push](https://i.gyazo.com/e43361db8f6e5f0b1e3cfac8c3840424.png)

At this point there will be no difference between master and your new branch. The differences will come after we make Commits.

2. **Commit** | Begin implementing your feature. If you want to add files, make sure they are added in the folder structure created when you first created the project. I recommend putting all assets in a folder in the "ProjectCovenant/Content" folder (ex. put your footsteps audio file in ProjectCovenant/Content/Audio/foosteps.wav). Commit often. Commit by clicking the "// WIP" Line in the main window. This brings up a panel on the right, showing the files you've edited. Click "Stage all changes", and write a short description on the bottom of the changes you've made to the branch thus far. Click the "Stage files/changes to commit" button to commit the changes to your local branch.

3. **Push** | To save or share your work, feel free to push your changes to remote. This will not affect the main branch of development (master). It's important to remember that any changes you make are not automatically sent to the central repository on GitHub (called "origin" in GitKraken). This is so that we can always ensure GitHub's master branch represents a functioning game that doesn't have errors and minimal bugs. Click the "Push" button near the top, then "Submit" to push your local branch to remote. It should now show up on the GitHub page and under the "REMOTE" tab in GitKraken.

4. **Pull Request** | Once you are satisfied with your implementation and its been tested thoroughly and the final changes pushed to the remote branch, you can submit a pull request. Go to the GitHub repo and then "Branches". Click on "New pull request" on your branch and click "Create pull request".

5. **Merge** | It is recommended that someone else review the changes before merging. Merging refers to applying the changes you made in your branch to the master branch. There may be conflicts that need to be sorted out before merging, such as if someone edited the same file you did in another branch. Resolve any conflicts. To perform the merge, click "Pull requests" from the GitHub repo, click on the pull request, then click the green buttons until they go away. Once the Merge is successful, you can also delete the Branch by clicking the Delete button for that Branch.

6. **Delete** | To keep the repository clean, delete the local branch by right clicking it in SourceTree and clicking "Delete". 