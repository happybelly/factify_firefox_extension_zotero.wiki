### Configuration (assuming windows 7) ###

From https://www.zotero.org/support/dev/source_code

1. Start from commandline: firefox.exe -p, create a profile named "20151021"

1. Install an add-on (e.g. firebug) from firefox's add-ons, so that a folder "extensions" under firefox's system folder (typically ``C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles\wmfnaos4.20151021\extensions``). This folder is important and will be used a lot.

1. Clone the zotero code to local folder "D:\Github\". Now the code is in  "D:\GitHub\zotero-factextractor".

1. Make a txt file named "zotero@chnm.gmu.edu". The file contains one line ``D:\GitHub\zotero-factextractor``. Be very careful the txt file **MUST NOT** contain file extensions ".txt" or whatsoever. 

1. Restart firefox "firefox.exe -p" to profile "20151021". You should be able to see Zotero or asked to install Zotero. At the same time, a folder named ``zotero`` is created under ``C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles\wmfnaos4.20151021\``. This ``zotero`` folder is the only folder that zotero can access (call local jars, write a file etc.).

    If not, check the folder ``C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles\wmfnaos4.20151021\extensions`` to see if the "zotero@chnm.gmu.edu" file is lost. Typically, if there is an error in "zotero@chnm.gmu.edu" that firefox is not able to load from "zotero@chnm.gmu.edu" then firefox will delete "zotero@chnm.gmu.edu".



