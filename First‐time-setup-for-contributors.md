**Note:** [You can refer to this resource to learn about GitHub terminology and concepts](https://github.com/patternfly/patternfly-design/wiki/Understanding-GitHub-Concepts).

# Table of contents 
- [Step 1&mdash;Fork the repo](#step-1-fork-the-repo)
- [Step 2&mdash;Configure your local environment](#step-2-configure-your-local-environment)
- [Step 3&mdash;Set up VS Code](#step-3-set-up-vs-code)

*** 

## Step 1&mdash;Fork the repo
1. Before you can contribute content, you’ll need to fork the upstream `patternfly-org` repo to your GitHub account.
    - [Create a GitHub account](https://github.com/) if you don’t already have one.
    - Once you’re logged in to GitHub, go to the [patternfly-org repo](https://www.github.com/patternfly/patternfly-org).
1. Fork the repo. 
    - In the top right-corner, under your GitHub icon, click **fork**: 
       
        <img width="600" alt="Screenshot 2025-02-14 at 11 44 10 AM" src="https://github.com/user-attachments/assets/b00bb8d8-fa01-4476-bea5-802afb2d7e75" />

    - Select **create fork** in the prompt that appears: 

       <img width="600" alt="Screenshot 2025-02-14 at 11 55 36 AM" src="https://github.com/user-attachments/assets/cf1b81cc-2757-4edf-b22d-c6b76419e92b" />

***

## Step 2&mdash;Configure your local environment
1. Create a folder in your computer’s **Documents** folder to store the repo content, and name it “repos”.
1. Clone the repo to this file location. If you already know how to clone you can do so and jump to the next step. Otherwise, follow these steps:
    1. Open your computer’s terminal.
    1. Type `pwd` and press **Enter**. This tells you where you’re located within your computer, like which directory you’re in and what files are listed there.
    1. Change directories based on where you want to install the repo. To install in the folder that you just made (/Users/username/documents/repos): 
        - Type `cd documents` and press **Enter**
        - Type `mkdir -p repos` and press **Enter**
        - Type `cd repos` and press **Enter**
        - Type `git clone`, followed by the URL for your `patternfly-org` GitHub fork: 
            - `git clone https://github.com/yourGitHubName/patternfly-org.git`. Replace “yourGitHubName” with your GitHub username. For example, if your GitHub name is “mmenestr”, you would use: `git clone https://github.com/mmenestr/patternfly-org.git.`
            - When submitting the command, you may get a pop-up prompting you to install something:
                  
                 <img width="600" alt="Screenshot 2025-02-14 at 11 57 40 AM" src="https://github.com/user-attachments/assets/27de88ed-c5c1-4273-b342-667b13f36a7e" />

              If you do, click **Install** and continue.
            - After installing, re-type the original command, remembering to replace “yourGitHubName” with your GitHub username.
       - Type `cd patternfly-org` and press **Enter**.
       - Type `git remote add upstream https://github.com/patternfly/patternfly-org.git` and press **Enter**.

***

## Step 3&mdash;Set up VS Code

1. Download [Microsoft Visual Studio Code](https://code.visualstudio.com/) (VS Code) or your code editor of choice. Note that our contribution instructions will refer to VS Code, but you can adapt them to your own editor.
1. In VS Code, open the `patternfly-org` file that you just created.

    <img width="600" alt="Screenshot 2025-02-14 at 12 43 08 PM" src="https://github.com/user-attachments/assets/2de2941a-237b-4066-a4a7-caaecf038f91" />

1. To turn on auto save, go to **Code** > **Preferences** > **Settings**:

    <img width="600" alt="Screenshot 2025-02-14 at 12 41 35 PM" src="https://github.com/user-attachments/assets/e50ec0c5-910a-43be-8553-9ea74cc0f55c" />

    In **Settings**, change "Files: Auto Save" to "afterDelay":

    <img width="600" alt="Screenshot 2025-02-14 at 12 42 24 PM" src="https://github.com/user-attachments/assets/c8b9df9a-649f-43f7-8183-f6c6095add29" />

***

You're done! Now, you're ready to follow our [contribution guide](https://github.com/patternfly/patternfly-org/wiki/Contribution-guide).

***

## Get help 

If you run into issues with this guide, or if you have any questions, reach out to Erin Donehoo (edonehoo).
