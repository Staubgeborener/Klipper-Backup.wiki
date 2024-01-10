In case you don't want to use the moonraker update manager, you can update the script yourself.

If the script is executed (e.g. with `./script.sh`) and a new update is available, you will be notified with the following message
> Klipper-backup is not up to date, consider making a git pull to update

To do so:
```shell
cd ~/klipper-backup && git pull
```

Keep in mind: Editing content inside the `klipper-backup` folder like the `script.sh` folder leads to git error messages which ask you to execute e.g. a `git push` command: Long story short, changing the `script.sh` could lead to problems (also with future updates), so don't do it. If you want a new feature, you are welcome to open a [pull request](https://github.com/Staubgeborener/klipper-backup/pulls) or a [feature request](https://github.com/Staubgeborener/klipper-backup/issues).

Let's move on: [Execute](Execute)