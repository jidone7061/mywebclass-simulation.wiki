# Project Setup Instructions 

## 1. GitHub

Create GitHub account and send your GitHub account name to John Idone. You will be added to the project as a Contributor so that you will have more than read-only rights.

## 2. Download and Install the Required software
The default installation options should suffice but you can customize if desired.

* Git: [git-scm.com](https://git-scm.com/downloads)
* Node.js: [nodejs.org](https://nodejs.org/)
* Python: [python.org](https://www.python.org/downloads/)
* PyCharm Community Edition: [jetbrains.com/pycharm](https://www.jetbrains.com/pycharm/download/)
* Microsoft Visual C++ 2015-2022 Redistributable: [microsoft.com](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022)

## 3. Clone the repo

Open PyCharm and start a New Project:

![pycharm-welcome-new-project](https://user-images.githubusercontent.com/123427680/226141666-825b1a24-ab5c-4e1f-8b0a-97c66646abe6.png)

If this isn't your first project, you will see this instead:

![pycharm-welcome-existing-project](https://user-images.githubusercontent.com/123427680/226141660-b19b75b3-67b9-4d0a-b79b-e14c23768758.png)

Sign in to GitHub. This will open a browser for you to complete the process:

![pycharm-github-oauth](https://user-images.githubusercontent.com/123427680/226141829-81bee3b3-9fc2-4287-9cb1-42ff3927fce2.png)
![pycharm-github-oauth-success](https://user-images.githubusercontent.com/123427680/226141851-559c9b42-f7f3-4fc4-bcb4-a9c01462cc7f.png)

Note that your are signed into GitHub. Input this URL: https://github.com/jidone7061/mywebclass-simulation.git and hit Clone.

![pycharm-input-repo-url](https://user-images.githubusercontent.com/123427680/226142097-81a20ef8-682e-44d6-a007-0023ffb969e9.png)


## 4. Install Node Dependencies and Run

Open the Terminal from the bottom menu. Enter the commands:
```
npm install
npm start
```

This will trigger webpack to open which will launch your browser to the project running on your localhost.