Now you need to initialize the GitHub repository:

```shell
cd ~/klipper-backup
sudo rm -r .git
git init
git add .
git commit -m "create repository"
git branch -M main
git remote add origin https://github.com/username/repository-name.git
git push -u origin main
```

([Again](Installation#important-notice), `username` and `repository-name` is the name of **your** repository!). If `git` asks for a password, there is a good chance you will have to enter your [token](https://github.com/Staubgeborener/klipper-backup/wiki/Installation#create-github-token).

Now visit the repository URL on GitHub, you should see some files there.

***

Let's move on: [Configuration](Configuration)