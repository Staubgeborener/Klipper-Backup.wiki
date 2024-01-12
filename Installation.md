> [!TIP]  
> These instructions will guide you through the setup in detail. For a shorter version with recommended settings, I recommend the [tl;dr version](https://github.com/Staubgeborener/klipper-backup/wiki/tldr).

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
```shell
git clone https://github.com/Staubgeborener/klipper-backup.git && chmod +x ./klipper-backup/script.sh && cp ./klipper-backup/.env.example ./klipper-backup/.env`
```
[Now edit your `.env` file](Installation%3A-Configuration#env).

# Choose the way of implementation
[1. For future moonraker updates](Installation%3A-Moonraker-Support) (**clearly recommended**)

[2. Independent of moonraker (manual updates necessary, i.e. with shell)](Installation%3A-Manual-Updates)