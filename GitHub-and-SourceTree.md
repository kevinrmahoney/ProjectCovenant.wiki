# Setup
## Create your accounts 

Create an account at http://www.github.com and https://id.atlassian.com/signup

These will be your GitHub and Atlassian accounts, which are necessary for maintaining our code repository.

## Get permissions

You must be granted permission to manage the ProjectCovenant repository. You may be able to access it, but you will not be able to make changes unless you are granted permissions.

https://github.com/RigelOrionBeta/ProjectCovenant

## Download SourceTree

Download SourceTree here. This is a GUI for Git, which allows you to manage the code repository on GitHub.

https://www.sourcetreeapp.com/

## SourceTree Setup
Open SourceTree and downloaded the embedded version of Git for only SourceTree and go through the Mercurial setup. Afterwards, go to File > Clone/New and click "Set up a remote account". Click "[+] Add an account", under "Hosting Service", click GitHub. Under "Authentication", click "Basic". Put your username for GitHub where it says "Username", then enter your password. You may have to click "Refresh Password".

**NOTE** If you have Multi-Factor Authentication (MFA) enabled on GitHub, you might have to turn this off before performing these steps. Go to GitHub, under your profile, then the Security section, disable MFA.

If you have set up your account correctly and you have the appropriate permissions, you should be able to see the ProjectCovenant repository. Click the repository and then click "Clone". Select where you would like to copy the repository on your local disk, then hit the "Clone" button.

## Download Unreal

Download the Unreal Engine here: https://www.unrealengine.com/en-US/blog

If you haven't already, set up an Epic account. Unreal will be downloaded as a program within the Epic Games Launcher.

## Unreal setup
Click the "Unreal Engine" tab on the top. Then click "Library" tab on the left. This will show you the projects you have. Launch the engine by clicking the button on the left. The Project Browser should pop up, showing nothing, or previous projects you've worked on. On the bottom right, select "Browse" and go to the folder you selected from the SourceTree setup above. Then select the "ProjectCovenant.uproject" file in that folder, and click open. This will import the project into the Unreal Engine and remember it for future use.

Double click the ProjectCovenant project to begin your work.