# git
This step should be clear to everyone, you need [git](https://git-scm.com/download/linux) for all this.

# Prepare GitHub repository
1. Log in to GitHub
2. Click on the `+` in the upper right corner
3. Click on "New repository"

![create-github-repository](https://i.imgur.com/pMKBQWt.png)

The most important part in the next window is here to give the repository a name, you will need this later.

# Create GitHub token
1. In GitHub, click on the profile in the upper right corner
2. click `Settings`
3. click `Developer settings`
4. click `Personal access tokens` (you can choose a classic token or a fine-grained token, doesn't really matter)
5. `Generate new token`

Copy the new token, you will need this later.

# Clone repository
Now the new repository has to be cloned to the machine. Login to your machine via `ssh` and at first, let's be sure you are in your `home` directory, so run `cd ~`. Now run this command in order to clone the repository:
```shell
git clone https://github.com/username/repository-name/
```
Where `username` is your GitHub username and `repository-name` is the given name of your [fresh created repository](#prepare-github-repository). You can simply copy/paste this information from your web browser. After cloning your repository, the system will automatically create a new folder, which is called like your repository name. You can simply check this with the `ls` command.

**To avoid misunderstandings: On the next pages, your cloned repository will be referred to as `repository-name`.**

# Choose the way of implementation
[1. For future moonraker updates (**recommended**)](Installation%3A-Moonraker-Support)

[2. Independent of moonraker (manual updates necessary, i.e. with shell)](Installation%3A-Manual-Updates)