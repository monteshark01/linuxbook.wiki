# Installing and Configuring Git in Ubuntu Linux
**_Step 1 - Need to update your system and install git client software and extra templates_**
``sudo apt update``
``sudo apt install git git-extras``

_**Step 2 - Create a git directory in your computer**_
```mkdir /home/git_folder`

_**Step 3 - Change to git_folder and initialize it**_
```git init`

_**Step 4 - Got to GitHub.com and create an account**_

_**Step 5 - Create a new repository (folder/project) with README factor.**_

_**Step 6 - Copy the URL of your repository**_

_**Step 7 - Return to git_folder in your computer and type:**_
`git remote add origin [paste the URL]`

_**Step 8 - Configure your name and email**_
`git config --global user.name "YourName"`
`git config --global user.email "email@example.com"`
`git pull origin master`
`git --set-upstream-to=origin/master`

_**Step 9 - Create a new file in the repository**_

_**Step 10 - Push all the files to the repository @ github.com**_
`git add -A` 

_**Step 11 - If the you want this version of the file to go upstream you need to commit.**_
`git commit -m "Attach a comment to this commit"`
`git push` 
_Enter your github.com account credentials!_

_**Step 12 - Login to github.com and verify the upload. **_   
