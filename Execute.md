There are three ways to run the script:
## Shell
Just start the script manually via the shell. Normally the script should already be executable if you have followed the wiki reasonably. Otherwise, do a `chmod +x ~/klipper-backup/script.sh`
```shell
~/klipper-backup/script.sh
```

The script automatically uses the current timestamp as the commit message and automatic determines the format for the timestamp based on the timezone (America: month/day/year, otherwise: day/month/year). If you want to customize this, you can either call the script as follows `~/klipper-backup/script.sh "this is my own commit message"` or adjust the corresponding [line](https://github.com/Staubgeborener/klipper-backup/blob/main/script.sh#L30C52-L30C52) in the `script.sh` file. This is completely optional.

## cron
Run the script when starting mainsailos respectively the 3d printer. Type `crontab -e` and add this line: 
```shell
@reboot /home/pi/klipper-backup/script.sh
```

Here is a one-liner which automatically creates the entry in cron:
```shell
crontab -l | { cat; echo "@reboot /home/pi/klipper-backup/script.sh"; } | crontab -
```

## Klipper macro
I created a klipper macro `[gcode_macro update_git]` to run the backup manually in the mainsailos gui. This requires the [G-Code Shell Command Extension](https://github.com/th33xitus/kiauh/blob/master/docs/gcode_shell_command.md) which you can get very easily through [KIAUH](https://github.com/th33xitus/kiauh).
A klipper macro can look like this:
```gcode
[gcode_macro update_git]
gcode:
    RUN_SHELL_COMMAND CMD=update_git_script

[gcode_shell_command update_git_script]
command: bash /home/pi/klipper-backup/script.sh
timeout: 90.0
verbose: True
```

(Keep in mind: If you use this macro like this, replace the user `pi` with your username if necessary.)

![klipper-backup-macro-image](https://i.imgur.com/UglWf6t.png)