This one is pretty simple, run the installation script:

```shell
curl -Lsk 'https://github.com/Staubgeborener/klipper-backup/raw/main/install.sh' | bash
```

***
Now you change the URL for the remote:
```shell
cd ./klipper-backup
git remote set-url origin https://github.com/username/repository-name
```
([Again](https://github.com/Staubgeborener/klipper-backup/wiki/Installation#clone-repository), `username` and `repository-name` is the name of **your** repository!)

***

**How to use:** The only way to update this script at this point is to run `./install.sh` from your repository now and then. The script is not only used for installation, but also checks whether there are current updates. A more elegant way is to use [moonraker](Moonraker-Support).

***

Let's move on: [Configuration](Configuration)