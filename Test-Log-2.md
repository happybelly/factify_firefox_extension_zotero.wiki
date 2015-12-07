# Test on new Zotero-factextractor #
by Lucas on 30 Nov.

## Test 7
**Test Purpose**: Check installation of Zotero-fact-extractor is able to download Rule_INPUT and RuleMatcher.json automatically.

**Test steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag zotero-factextractor_acaa8931.xpi to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Drag a PDF file to initiate the creation of Rule_INPUT and RuleMatcher.json files in the zotero.

* Step 4: Drag the testBatch6.jar to the zotero folder and check if Rule_INPUT and RuleMatcher.json is created.

**Test results**: Successful installation. Zotero api able to download the 2 files automatically.