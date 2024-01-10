## This is for users who have used `klipper-backup` before release 1.0

Unfortunately, there is no migration script to automate this process, but the steps are very clear:
1. Go into your home directory: `cd ~`
2. Backup you `.env`: `cp ~/klipper-backup/.env ~` (you can use some old information later)
3. Delete the old `klipper-backup` folder: `sudo rm-r ~/klipper-backup`
4. Clone the new `klipper-backup` version: `git clone https://github.com/Staubgeborener/klipper-backup.git && cp ./klipper-backup/.env.example ./klipper-backup/.env`
5. Now use the information from your `.env` backup file and edit the `.env` file. You can still use your old token, for example. **But please be patient about the new `.env` syntax! DON'T just copy the old `.env` file into the new folder, this will NOT work!** Just look how your old `.env` looks `cat ~/.env`, the new one `cat ~/klipper-backup/.env` and read [this section](Installation%3A-Configuration#env)