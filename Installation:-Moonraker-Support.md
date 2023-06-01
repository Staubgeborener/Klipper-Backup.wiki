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

(Keep an eye to line #3 `path`, this one has to be replaced with your repository name)

3. A firmware/machine restart is always good at this point.

***

**How to use:** You can now update the script at any time via moonraker.

***

Let's move on: [Configuration](Configuration)