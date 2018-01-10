# How do I move my local Eclipse project to GIT?

Remember that GIT is a distributed versioning system. You will have a local repo directory on your computer tied to a remote repo on the GIT server.

  - Right click on your project in Eclipse.
  - Pick team->ShareProject
  - If you have multiple control plugins installed (like SVN and GIT) then Eclipse will ask you to pick. Pick GIT.

You now have the "Configure Git Repository" form. Git keeps all of its repositories in a central repository directory. This form allows you to create a new repository within the central directory.
  - Click on "Create..."
  - Browse to Git's central directory. For me it is "C:\Users\ccantrell\git"
  - Now add the name of the repository. For instance "C:\Users\ccantrell\git\FunCode"
  - Click Finish

![https://github.com/team5858/README/blob/master/ConfigureGitRepository.jpg](https://github.com/team5858/README/blob/master/ConfigureGitRepository.jpg)

Eclipse has moved the project to the new directory for you.

Next you need to create the project in your GIT area using the web browser.
  - Click on New to create a new repo with the web browser
  - Click the box to initialize it with a README
  - Click on "Clone or download"
  - Click the button beside the URL to copy it to the clipboard

Back to Eclipse.
  - Right click the project
  - Pick team->commit
  - Drag all files from Unstaged to staged
  - Give a commit message
  - Click "Commit and Push"

You will get a dialog with info about where to link this project. Eclipse will use the info you just copied into your clipboard. Add user and password.

Click "Next" and "Next" again



# How do I pull an existing GIT project into Eclipse?