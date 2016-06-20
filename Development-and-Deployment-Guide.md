### Development Guide
#### Configuration of zotero-factextractor (assuming windows 7) ####

From https://www.zotero.org/support/dev/source_code

1. Start from commandline: firefox.exe -p, create a profile named "20151021"

1. Install an add-on (e.g. firebug) from firefox's add-ons, so that a folder "extensions" under firefox's system folder (typically ``C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles\wmfnaos4.20151021\extensions``). This folder is important and will be used a lot.

1. Clone the zotero code to local folder "D:\Github\". Now the code is in  "D:\GitHub\zotero-factextractor". This zotero-factextractor folder is called ``zotero source code folder``.

1. Make a txt file named "zotero@chnm.gmu.edu". The file contains one line which is the path of ``zotero source code folder``, in this case ``D:\GitHub\zotero-factextractor``. Be very careful the txt file **MUST NOT** contain file extensions ".txt" or whatsoever. 

1. Restart firefox "firefox.exe -p" to profile "20151021". You should be able to see Zotero or asked to install Zotero. At the same time, a folder named ``zotero`` is created under ``C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles\wmfnaos4.20151021\``. This zotero folder (called ``zotero data folder``) is the the place where zotero put everything (e.g. local jars, pdfs etc.).

    If not, check the folder ``C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles\wmfnaos4.20151021\extensions`` to see if the "zotero@chnm.gmu.edu" file is lost. Typically, if firefox is not able to load from "zotero@chnm.gmu.edu" file then firefox will delete "zotero@chnm.gmu.edu" file.

1. Copy factExtractor.jar and Rule_INPUT folder to ``zotero data folder``. NOTE: keep the name of factExtractor.jar and Rule_INPUT folder as it is

### Deployment Guide (zotero-factextractor) #######

1. Zip the content of ``zotero source code folder`` (not including the folder) to zotero.zip and rename the file extension to ``.xpi`` .

2. Drag zotero.xpi to firefox and firefox will ask if to install zotero.xpi.

3. Copy factExtractor.jar and Rule_INPUT folder to ``zotero data folder``. NOTE: keep the name of factExtractor.jar and Rule_INPUT folder as it is  

### Deployment Guide (server side) #######

The server side is written in GO, to listen on port 3333 to receive facts files uploaded from Zotero. The httprequest sent from Zotero is ``http://serverip:8080/upload?uri=filename&id=username``. NginX will redirect the request from 8080 to 3333 (configuration is in /etc/nginx/sites-available/default)

1. source code is in ``https://github.com/happybelly/facts-server``

2. build: ``go build``

3. run the application

### Debug

The recommended way to debug is to use Zotero's debug log, see Advanced->General->Debug Output Logging->Enable.

To write to the debug file, use Zotero.debug("my message"); in your code.