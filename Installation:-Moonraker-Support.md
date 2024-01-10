Add this section to your `moonraker.conf` to get latest updates (not sure how to edit files in terminal? See [this](https://github.com/Staubgeborener/klipper-backup/wiki/Configuration#how-can-i-edit-files-in-terminal)):

```ini
[update_manager klipper-backup]
type: git_repo
path: ~/klipper-backup
origin: https://github.com/Staubgeborener/klipper-backup.git
managed_services: klipper
primary_branch: main
```

A firmware/machine restart is always good at this point.

***

**How to use:** You can now update `klipper-backup` at any time via moonraker.

Mainsail example: `Machine > Update Manager`

![mainsail-update-manager](https://i.imgur.com/g9KVlN6.png)

***

Let's move on: [Execute](https://github.com/Staubgeborener/klipper-backup/wiki/Execute)