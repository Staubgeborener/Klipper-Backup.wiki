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