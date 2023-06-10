1. Login to your machine via `ssh` and run these commands:

```shell
cd ~
git clone https://github.com/Staubgeborener/klipper-backup klipper-backup-main
chmod +x ./klipper-backup-main/*.sh && ./klipper-backup-main/install.sh
```

After the installation, you should see a `klipper-backup` folder in your home directory (`ls -l ~`)

2. Now, add this section to your `moonraker.conf` to get latest updates (not sure how to edit files in terminal? See [this](https://github.com/Staubgeborener/klipper-backup/wiki/Configuration#how-can-i-edit-files-in-terminal)):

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

Mainsail example: `Machine > Update Manager`

![mainsail-update-manager](https://i.imgur.com/g9KVlN6.png)

***

Let's move on: [Initialize GitHub repository](https://github.com/Staubgeborener/klipper-backup/wiki/Installation:-Initialize-GitHub-repository)