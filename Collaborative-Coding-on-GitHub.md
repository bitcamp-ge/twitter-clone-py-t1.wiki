**[English][en]** - [ქართული][ge]

This page explains how to create your own branch of a GitHub project, commit changes, push changes, opening pull request and more.

# Getting started

First thing you got to do to start working on task assigned to you is cloning the project [repository](https://docs.github.com/en/repositories).

You can **clone** the repository no your local machine using this [terminal](https://en.wikipedia.org/wiki/Terminal_emulator) command:

```bash
git clone <repository URL>
```

In our case the *repository URL* would be `https://github.com/bitcamp-ge/twitter-clone-py-t1` so the command would be like:

```bash
git clone https://github.com/bitcamp-ge/twitter-clone-py-t1
```

> #### Note
> You should **always** clone code from the *main* [branch](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches).

# Making your own branch

**Great!** Now that you have cloned the project repository you can start working on your task. But you should **never push changes to the *main* branch.** Instead you have to create your own branch, for your own task, to make your own changes to the code. To do so you can use this command:

```bash
git checkout -b <branch name>
```

Its a good practice to include the number of your task and its shortened name. If you are tasked with creating README.md file and your task number is #1 you can write the command like this:

```bash
git checkout -b 1-add-readme
```

**Perfect!** Now that we have our own branch we can start with coding!

You can create all of the files necessary for your task and use the command `git add <file name>` to add the file to the [staging area](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

> #### Note
> To add all of the files that you have created you can use command `git add .` 

# Committing changes

Now that you can your own branch and you have added some files to the staging area you can start committing those changes.

You can commit changes with this command:

```bash
git commit <file name> -m <commit message>
```

So for example: if you want to commit your `README.md` file you can just do:

```bash
git commit README.md -m "Add README.md"
```

**But wait!** When writing commit messages, its a good practice to include the number of your task. So if your task number is #1 you must write:

```bash
git commit README.md -m "#1 Add README.md"
```

Now you're code is ready to be pushed!


> #### Note
> **ALWAYS WRITE EXPLICIT AND CLEAR COMMIT MESSAGES.**

# Pushing changes

Now that you have made changes on your local machine. Its time to [push](https://docs.github.com/en/get-started/using-git/pushing-commits-to-a-remote-repository) this changes to the repository too for everyone else to see.

Normally you would use this command to push your commits:

```bash
git push
```

But since we are working on our own branch we have to specify what branch we are pushing to. So if our branch name is *1-add-readme* you would write:

```bash
git push origin 1-add-readme
```

**And that's it!** You have created your own branch and pushed your code to it. Next thing we have to do is [merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request) this branch to the *main* branch. We can do that by opening a [pull request](https://docs.github.com/en/pull-requests) or **PR** for short.

# Pull request

For this you have to check out your branch you just created on the GitHub repository's website. You can select the branch you just created and you will be asked if you want to merge the branch to the *main* branch. By pressing the green button you will open a **pull request** and now all you have to do is wait for your teammates to review your code.

After review is over and your teammates approve your code you can merge your branch into the *main* branch.

> #### Note
> Always write descriptive pull request descriptions.

# Additional resources

- docs.github.com - [GitHub basics](https://docs.github.com/en/get-started/quickstart/hello-world)
- git-scm.com - [Git tutorial](https://git-scm.com/docs/gittutorial)
- vickysteeves.gitlab.io - [Collaborating with Git](https://vickysteeves.gitlab.io/collaborating-with-git/collaborating-with-git.html)

[en]: https://github.com/bitcamp-ge/twitter-clone-py-t1/wiki/Collaborative-Coding-on-GitHub
[ge]: https://github.com/bitcamp-ge/twitter-clone-py-t1/wiki/%E1%83%97%E1%83%90%E1%83%9C%E1%83%90%E1%83%9B%E1%83%A8%E1%83%A0%E1%83%9D%E1%83%9B%E1%83%9A%E1%83%9D%E1%83%91%E1%83%90-GitHub%E2%80%90%E1%83%96%E1%83%94