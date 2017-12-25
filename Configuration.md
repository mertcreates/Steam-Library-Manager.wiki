![](https://raw.githubusercontent.com/RevoLand/Steam-Library-Manager/master/Extras/Screenshots/Wiki/SettingsTab.png)

### General Settings
**Game sorting method:** 

Used to determine how to list applications in [[Application Panel|Using SLM#2-application-panel]].

**Game size calculation method:** 

Used to determine how to measure size of applications. Using "ACF" method will directly use the size information from the .ACF file and it is the fastest method that is currently available. Setting this option to "Enum" will be extremely slower depending on the size of Library.

**Archive size calculation method:**

Used to determine how to measure size of compressed applications. Using "compressed" will directly get the archive size while using "uncompressed" manually determine the real file size. Setting this option to "uncompressed" might be also slower depending on the size of the Library.

**Move files sync'ed if bigger than (MB)**

The files bigger than selected option will be moved synchronously while the smaller files being moved asynchronously.

**Advanced Logging (requires restart)**

Enabling this option will start logging things for SLM, Task Manager, Library and Application under /Logs/ folder.

**View Logs**

Opens the /Logs/ folder, if exists.

**Clear Header Image Cache**

Clears the /.slmcache/ folder, if exists. Which is used to store the header images of applications to show under [[Application Panel|Using SLM#2-application-panel]].

**Include search results**

Enabling this option will keep searching for the given text even if you select a different library.

**Play a sound on completion**

Enabling this option will play Windows' "Exclamation" sound when the [[Task Manager|Using SLM#task-manager-tab]] finishes it's tasks.

**Check for Updates at Startup**

Enabling this option will check for updates quietly each time you run SLM.

**Check for Updates**

Checks for updates from GitHub repository.

**Donate button**

Opens [[Donations]] wiki page in default browser.

### Task Manager Defaults
The options set here will be used by [[Task Manager|Using SLM#task-manager-tab]] to determine the default values of new tasks.

**Remove Original Files**

Removes the source files if the task completed successfully.

**Compress**

Compresses the application files at target library with Windows' own zip method.

**Report File Movement**

You will get movement logs from active tasks in [[Task Manager Logs|Using SLM#3-task-manager-logs]] panel.

**Start Task Manager on Startup**

Enabling this option will automatically start [[Task Manager|Using SLM#task-manager-tab]] when you start SLM.