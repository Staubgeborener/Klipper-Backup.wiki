There are two ways to run the script:
## cron
Run the script when starting mainsailos respectively the 3d printer. Type `crontab -e` and add this line: 
```shell
@reboot /home/pi/repository-name/script.sh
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

![klipper-backup-macro-image](https://i.imgur.com/UglWf6t.png)