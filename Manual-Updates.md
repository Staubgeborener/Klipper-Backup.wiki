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

**How to use:** The only way to update this script at this point is to run `./install.sh` from your repository now and then. The script is not only used for installation, but also checks whether there are current updates. A more elegant way is to use [moonraker](Moonraker-Support).

***

Let's move on: [Configuration](Configuration)