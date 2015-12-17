# Test on Zotero-factextractor and factExtractor.jar (ddb3a57) #

By Lucas on Dec. 16, 2015

## Test9
**Test Purpose**: Installation of Zotero-factextractor and factExtractor.jar

**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Click "Turn on Fact extractor".

* Step 4: Drag a PDF file to initiate installation of factExtractor.jar and other components.

**Test Results**: Successful installation. Zotero able to install the factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. 

Note: Only dragging a PDF file to zotero can initiate installation of the factExtractor.jar and other components. Dragging other files will not initiate the installation. Tested with non-PDF files. 

**Note by huangxc: The three operations described [here](https://github.com/happybelly/zotero-factextractor/wiki/Zotero-factExtractor-Installation-and-Functions) will also initiate installation. Please test.**


## Test10 
**Test Purpose**: Ensure that there are no bugs/errors on the basic functions of Zotero-factextractor. 

#### Test A.3: Drag & Drop Method
**Test Steps**:
* Step 1: Click "Turn on Fact extractor" to allow drag & drop.

* Step 2: Drag a PDF file to Zotero-factextractor.

* Step 3: Check if the user has uploaded a fact file to the database and server.

*Step 4: Repeat Step 2 but instead of a PDF file, drag non-PDF files (e.g. .html files, .txt files and etc)

**Test results**: Facts are extracted normally and sent to the database and server and PDf file is stored in zotero folder. No Bugs or crashes found. Non-PDF files are not extracted and ignored but stored in zotero folder.

#### Test B.3: Right click to extract facts

#### Test C.3: Batch files extraction (right click to extract)

#### Test D.4: Batch files extraction (drag & drop method)

#### Test E.4: Save as Snapshot