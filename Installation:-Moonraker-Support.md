1. Login to your machine via `ssh` and run these commands:

```shell
cd ~
git clone https://github.com/Staubgeborener/klipper-backup
```

***
Now you change the URL for the remote:
```shell
cd ./klipper-backup
git remote set-url origin https://github.com/username/repository-name
```
([Again](https://github.com/Staubgeborener/klipper-backup/wiki/Installation#important-notice), `username` and `repository-name` is the name of **your** repository!)

2. Now, add this section to your `moonraker.conf` to get latest updates:

```ini
[update_manager client klipper-backup]
type: git_repo
path: ~/klipper-backup
origin: https://github.com/Staubgeborener/klipper-backup.git
install_script: install.sh
is_system_service: False
primary_branch: main
```

3. A firmware/machine restart is always good at this point.

***

**How to use:** You can now update `klipper-backup` at any time via moonraker.

***

Let's move on: [Configuration](Configuration)