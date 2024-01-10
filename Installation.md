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

# Install klipper-backup
`git clone https://github.com/Staubgeborener/klipper-backup.git && cp ./klipper-backup/.env.example ./klipper-backup/.env`

[Now edit your `.env` file](https://github.com/Staubgeborener/klipper-backup/wiki/Configuration#env).

# Important notice
**To avoid misunderstandings: On the next pages, your repository hosted on GitHub will be referred to as `repository-name`.**

# Choose the way of implementation
[1. For future moonraker updates](Installation%3A-Moonraker-Support) (**clearly recommended**)

[2. Independent of moonraker (manual updates necessary, i.e. with shell)](Installation%3A-Manual-Updates)