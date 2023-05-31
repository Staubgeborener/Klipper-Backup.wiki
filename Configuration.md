## .env

Now you need your [GitHub token](https://github.com/Staubgeborener/klipper-backup/wiki/installation#create-github-token).

1. Open the `.env` file inside your repository (for example with `vi`, `vim` or `nano`)
2. Copy the new token into the `.env` file at `github_token`
3. Add your username in `github_username`
4. Change the `github_repository` to your backup repository name in GitHub (which was called `repository-name`)

Adjust the remaining paths in the `.env` file where your files are located, or add even more file.  All files defined here (**note the pattern!** It must start with `path_` followed by the path) are considered in the backup. I am using the default paths.

For example: Since I like to sort the files in appropriate folders, I have adjusted the parameter `backup_folder` with `klipper`. In this case, all klipper files are stored inside a folder which is called `klipper`. You could also use `backup_folder=.` for example - with this kind of pattern, all klipper files are located directly inside your backup repository instead of an extra folder. You can play around with this parameter.

## .gitignore
There is also another hidden file which is called `.gitignore`. All filenames mentioned here will not be included in the backup and thus not uploaded to GitHub. This is important because you do not want to have sensitive data like passwords, tokens, etc. in a public backup.
By default, the `.env` file and the `secrets.conf` are included in the `.gitignore` and can be extended accordingly.

***

Last, but not least: [Execute](execute)