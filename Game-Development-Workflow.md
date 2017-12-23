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

2. **Branch** | To Branch from master, make sure you have the master branch selected on the left side, and click "Branch". Type the name of the branch (one word description of what you're doing in that branch) and hit enter.

![Branching](https://i.gyazo.com/713dbe72eacd736a18b1a5dde4570993.gif)

This creates a branch in your local repository. Now you need to Push your new branch into the online repository.

3. **Push** | You should push your branch to the online repository by simply clicking Push in SourceTree. 

![Pushing](https://i.gyazo.com/f00221bb69d7b21f26815e1f658ef722.gif)

If you head over to the GitHub repository, you can confirm this was successfully pushed by checking our branches page:

![Result of a Push](https://i.gyazo.com/e43361db8f6e5f0b1e3cfac8c3840424.png)

At this point there will be no difference between master and your new branch. The differences will come after we make Commits.

4. **Commit** | First, you need to stage your changes. Depending on the size of the files, this may take some time. The program will look unresponsive during this time. Be patient while its staging the files and don't close the program until the files are staged. If you are dealing with large files above 1MB, you may want to stage the files one by one.

![Staging your changes](https://i.gyazo.com/d01c2a1761f787fd31be5fc01f53fd0d.gif)

Once files are staged, write a summary of the changes in the box below, and hit "Commit".

![Committing your changes](https://i.gyazo.com/9a757e96ad99b48f8e96609c3818e06f.gif)

5. **Push** | To push your commits from your local repository to the GitHub repository, perform the same steps as were done in the "Push Branch" step above. This time, you will be pushing a commit. Do this often to save your progress online.

![Push your commits](https://i.gyazo.com/1ca63ce671d069370f8e535b8057560e.gif)

Perform Commits and Push (steps 4 and 5) them as you make progress. Once you feel you are done with this part of your work, you can proceed to the next step to begin the process of adding it to the master branch.

6. **Pull Request** | Once you are satisfied with your implementation and its been tested thoroughly and the final changes pushed to the remote branch, you can submit a pull request. Go to the GitHub repo and then "Branches". Click on "New pull request" on your branch and click "Create pull request".

![Create a pull request](https://i.gyazo.com/d8742ee001db5b83284f3cc5a574d5d0.gif)

7. **Merge** | It is recommended that someone else review the changes before merging. Merging refers to applying the changes you made in your branch to the master branch. There may be conflicts that need to be sorted out before merging, such as if someone edited the same file you did in another branch. Resolve any conflicts. To perform the merge, click "Pull requests" from the GitHub repo, click on the pull request, then click the green buttons until they go away. Once the Merge is successful, you can also delete the Branch by clicking the Delete button for that Branch.

![Merge your branch](https://i.gyazo.com/e8750324fbb340a010a770efba55adab.gif)

8. **Delete** | To keep your local repository clean, delete the local branch by right clicking it in SourceTree and clicking "Delete". Make sure you have switched back to the master branch before doing this (double click on master), or you will get an error. You cannot delete a branch that you currently using.

![Delete your branch](https://i.gyazo.com/6d6b476192189ca065aa739faaf1a8c5.gif)