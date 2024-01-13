## Q&A
**Question:** In the .env file, everything always starts with `path_` and is followed by a name. Is it important what comes after `path_`?

**Answer:** No. You can write anything you want here, `path_klipperdata` is just as correct as `path_whateveriwant`, the script only looks for the pattern `path_`.

***

**Question:** I want to push folders recursively with subfolders, how does it work?

**Answer:** In the .env file, manually add each folder to be pushed. Do not expect `path_singlefile=printer_data/config/*` to push all subfolders in `/config/`! This is not the case. So if, for example, you now have subfolders `1` and `2` in `/config/` and these should also be pushed, then adapt your .env as follows
```ini
path_klipperdata=printer_data/config/*
path_myfolderone=printer_data/config/1/*
path_myfoldertwo=printer_data/config/2/*
```

***

**Question:**  How do I restore a backup?

**Answer:** Before you start expecting a script: you can also restore manually in a few minutes. Simply clone your own repository with `git clone https://github.com/yourgithubname/yourrepository/` and manually copy `cp` or move `mv` the data to the original locations. Simply take your .env file as a guide. It really only takes a few minutes and sounds more dramatic than it is, but a separate script just for this would only lead to more problems as the automation hardly works.