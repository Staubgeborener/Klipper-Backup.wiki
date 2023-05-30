Now you need your [GitHub token](https://github.com/Staubgeborener/klipper-backup/wiki/installation#create-github-token).

1. Open the `.env` file inside your repository (for example with `vi`, `vim` or `nano`)
2. Copy the new token into the `.env` file at `github_token`
3. Add your username in `github_username`
4. Change the `github_repository` to your backup repository name in GitHub (which was called `repository-name`)

Adjust the remaining paths in the `.env` file where your files are located, or add even more file.  All files defined here (**note the pattern!** It must start with `path_` followed by the path) are considered in the backup. I am using the default paths.

For example: Since I like to sort the files in appropriate folders, I have adjusted the parameter `backup_folder` with `klipper`. In this case all klipper files are stored inside a folder which is called `klipper`. You could also use `backup_folder=.` for example - with this kind of pattern, all klipper files are located directly inside your backup repository instead a extra folder. You can play around with this parameter.

***

Last, but not least: `[Execute](execute)`