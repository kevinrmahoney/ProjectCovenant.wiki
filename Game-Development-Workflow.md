# Initialization
Before following the workflow following the below steps to initialize your environment.

Make sure you have downloaded GitKraken and Unreal Engine:
https://www.gitkraken.com/
https://www.unrealengine.com/

1.  **Clone** | After signing in, go to File > Clone Repo. In the popup and on the left, click "Clone", then "GitHub.com", then find "ProjectCovenant". Browse for a place to put this (I recommend NOT on your SSD) then click "Clone the repo!". This will download the files from GitHub to your local machine (this is called cloning, and you should only have to do this once).
2.  **Download Unreal Engine** | Download the Unreal Engine from the Epic Games launcher.
3.  **Launch Unreal Engine** | Launch the engine. You will use the Unreal Editor to open the project you just downloaded. A window will come up, and ProjectCovenant may be there depending on if Unreal was able to automatically find the project files. If not, hit the "Browse" button on the bottom right and find the root folder from step 1.
4. **Launch Project** | As a test, attempt to launch the project.

# Workflow

Follow the workflow below to edit the project itself. It's important that you try to follow these steps as it attempts to minimize compatibility issues and promotes organization.

1. **Branch** | Whenever you want to work on something that changes the game, whether its audio, level design, textures, models, or code, first create a branch in Git. To do this, go to GitKraken and double click "master" under the "REMOTE" heading on the left. This makes sure you have the master branch checked out. Then click "Branch" near the top and enter a branch name, generally the feature you wish to start working on (Movement, Ambience, GroundTexture, etc). Once you've created the branch, you should see it under "LOCAL". 
2. **Commit** | Begin implementing your feature. If you want to add files, make sure they are added in the folder structure created when you first created the project. I recommend putting all assets in a folder in the "ProjectCovenant/Content" folder (ex. put your footsteps audio file in ProjectCovenant/Content/Audio/foosteps.wav). Commit often. Commit by clicking the "// WIP" Line in the main window. This brings up a panel on the right, showing the files you've edited. Click "Stage all changes", and write a short description on the bottom of the changes you've made to the branch thus far. Click the "Stage files/changes to commit" button to commit the changes to your local branch.
3. **Push** | To save or share your work, feel free to push your changes to remote. This will not affect the main branch of development (master). It's important to remember that any changes you make are not automatically sent to the central repository on GitHub (called "origin" in GitKraken). This is so that we can always ensure GitHub's master branch represents a functioning game that doesn't have errors and minimal bugs. Click the "Push" button near the top, then "Submit" to push your local branch to remote. It should now show up on the GitHub page and under the "REMOTE" tab in GitKraken.
4. **Pull** | Once you are satisfied with your implementation and its been tested thoroughly and the final changes pushed to the remote branch, you can submit a pull request. Go to the GitHub repo and then "Branches". Click on "New pull request" on your branch and click "Create pull request".
5. **Merge** | It is recommended that someone else review the changes before merging. Merging refers to applying the changes you made in your branch to the master branch. There may be conflicts that need to be sorted out before merging, such as if someone edited the same file you did in another branch. Resolve any conflicts. To perform the merge, click "Pull requests" from the GitHub repo, click on the pull request, then click the green buttons until they go away.
6. **Delete** | To keep the repository clean, delete the branch from remote by right clicking it in GitKraken and clicking "Delete <branchnamehere>". You can delete the local repository as well.
7. **Download master** | Download your changes to master by checking out master by double clicking it in GitKraken under "REMOTE" and clicking "Reset Local to Here". This ensures the next branch you work on is using the most up-to-date version of the game.