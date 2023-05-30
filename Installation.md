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
2. click "Settings"
3. click "Developer settings"
4. click "Personal access tokens"
5. Generate new token

Copy the new token, you will need this later.

# Clone repository
Now the new repository has to be cloned to the machine. Login to your machine via `ssh` and at first, let's be sure you are in your `home` directory, so run `cd ~`. Now run this command in order to clone the repository:
```shell
git clone https://github.com/username/repository-name/
```
Where `username` is your GitHub username and `repository-name` is the given name of your [fresh created repository](#prepare-github-repository). You can simply copy/paste this information from your web browser. After cloning your repository, the system will automatically create a new folder, which is called like your repository name. You can simply check this with the `ls` command.

**To avoid misunderstandings: On the next pages, your cloned repository will be referred to as `repository-name`.**

# Now you have to choose the way of implementation
[1. For future moonraker updates (**recommended**)](#Moonraker-Support)

[2. Independent of moonraker (manual updates necessary, i.e. with shell)](#Manual-Updates)

## Moonraker-Support
1. Login to your machine via `ssh` and run these commands:

```shell
cd ~
git clone https://github.com/Staubgeborener/klipper-backup
cp ./klipper-backup/.env.example ./repository-name/.env
```
([Again](https://github.com/Staubgeborener/klipper-backup/wiki/Installation#clone-repository), `repository-name` is the name of **your** repository!)

2. Now, add this section to your `moonraker.conf` to get latest updates:

```ini
[update_manager client klipper-backup]
type: git_repo
path: ~/repository-name
origin: https://github.com/Staubgeborener/klipper-backup.git
install_script: install.sh
is_system_service: False
primary_branch: main
```

(Keep an eye to line #3 `path`)

3. A firmware/machine restart is always good at this point.

## Manual-Updates
This one is pretty simple, run the installation script:

```shell
curl -Lsk 'https://github.com/Staubgeborener/klipper-backup/raw/main/install.sh' | bash
```

***

Now copy the `.env` file into your own repository:
```shell
cp ./klipper-backup/.env.example ./repository-name/.env
```
([Again](https://github.com/Staubgeborener/klipper-backup/wiki/Installation#clone-repository), `repository-name` is the name of **your** repository!)

***

Let's move on: [Configuration](Configuration)