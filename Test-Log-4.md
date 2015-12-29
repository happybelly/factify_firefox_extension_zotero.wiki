# Test on Zotero-factextractor and factExtractor.jar ([ddb3a57] (https://github.com/happybelly/zotero-factextractor/commit/ddb3a57eb2702bbcb80b2bc02f913f9c6956f1cf)) on Mozilla Firefox ([Version 41.0] (https://ftp.mozilla.org/pub/firefox/releases/41.0/win32/en-US/Firefox%20Setup%2041.0.exe)) #

By Lucas on Dec. 18, 2015

## Test I
**Test purpose**: Installation of Mozilla Firefox Version 41.0

**Test Steps**:
* Step 1: Download the Mozilla Firefox Version 41.0.exe.

* Step 2: After installation, open Mozilla Firefox and open the menu.

* Step 3: Open options. Click “Advanced” and then click the “Updates” tab.

* Step 4: Select on "Never check for updates" and restart browser.

**Notes**: This is to prevent automatic updates which hinders with the tests. 

## Test II
**Test Purpose**: Installation of Zotero-factextractor and factExtractor.jar

#### Test II.1.2 - Drag and Drop Installation
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Click "Turn on Fact extractor".

* Step 4: Drag a PDF file to initiate installation of factExtractor.jar and other components.

**Test Results**: Successful installation. Zotero able to install the factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. 

#### Test II.2.2 - Save as Snapshot Installation
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Click "Turn on Fact extractor".

* Step 4: Open a PDF in browser and save as snapshot to initiate the installation.

**Test Results**: Successful installation. Zotero able to install the factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. 

#### Test II.3.2 - "Right Click to extract" installation
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Drag in a PDF file with "Turn on Fact extractor" being off and right click to extract facts to initiate the installation.

**Test Results**: Successful installation. Zotero able to install the factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. 

Note: Only a PDF file to zotero can initiate installation of the factExtractor.jar and other components. Dragging other files will not initiate the installation. Tested with non-PDF files. 

#### Test II.4.2 - False positive 
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Drag a PDF file to zotero browser. Click "X" to not install the fact extractor.

**Test Results**: No installation occurred of factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. No prompt window when non-PDFs were used for initiating installation.

## Test III (User: Anonymous)
**Test Purpose**: Test Zotero-factextractor with **Mozilla Firefox Version 41.0 with internet on.**

#### Test III.A: Drag & Drop Method

##### Test III.A.1.4: Drag & Drop Method - PDF
**Test Steps**:
* Step 1: Click "Turn on Fact extractor" to allow drag & drop.

* Step 2: Drag a PDF file to Zotero-factextractor.

* Step 3: Check if the user has uploaded a fact file to the database and server.

**Test results**: Facts are extracted normally and sent to the database and server and PDf file is stored in zotero folder. No Bugs or crashes found.

**User Experience: When extracting facts from drag & drop, put up a prompt window to notify that its extracting facts.**

##### Test III.A.2.4: Drag & Drop Method - Non-PDF
**Test Steps**:
* Step 1: Click "Turn on Fact extractor" to allow drag & drop.

* Step 2: Drag a non-PDF file (eg. txt file, .html file) to Zotero-factextractor.

* Step 3: Check if the user has uploaded a fact file to the database and server.

**Test results**: Non-PDF file are not extracted and ignored but stored in zotero folder. No Bugs or crashes found.

##### Test III.A.3.4: Extreme Case (Concurrent extraction)
**Test Purpose**: To determine after deleting factExtractor.jar and concurrently extract facts will cause any bugs or crashes. 

**Test Steps**:
* Step 1: Delete the factExtractor.jar in the zotero folder. 

* Step 2: Open the menu and open Options. 

* Step 3: Open Advanced section. Click Network and clear Cached Web Content. Restart Broswer

* Step 4: Drag 2 PDF file into zotero browser concurrently and click Ok when the install prompt window appears. 

* Step 5: Check if the user has uploaded 2 fact files to the database and server.

**Test results**: Both fact files are uploaded to the database and server. No crashes/bugs after this case. 

#### Test III.B: Right to extract facts

##### Test III.B.1.4: Right click to extract facts - PDFs
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put PDF file into Zotero browser. 

* Step 2: Right click the PDF file and extract facts. 

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. The Non-PDF files are not uploaded and ignored. No bugs or crashes found.

##### Test III.B.2.4: Right click to extract facts - Non-PDFs
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put Non-PDF files (e.g. .html files, .txt files and etc) into Zotero browser. 

* Step 2: Right click the Non-PDF file and extract facts. 

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: No facts extracted and sent to database/server. 

##### Test III.B.3.4: Extreme case (Concurrent Extraction)
**Test Steps**:
* Step 1: Delete the factExtractor.jar in the zotero folder. 

* Step 2: Open the menu and open Options. 

* Step 3: Open Advanced section. Click Network and clear Cached Web Content. Restart Broswer

* Step 4: Turn off the "Turn on Fact extractor" and put PDF files into Zotero browser. 

* Step 5: Right click and extract the files concurrently and click "Ok" when the installation prompt windows appear. 

* Step 6: Check if the user has uploaded fact files to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. No bugs or crashes after this extraction. 

#### Test III.C: Batch file extraction (Right click to extract)

##### Test III.C.1.4: Batch File extraction - PDF
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put PDF files into Zotero browser. 

* Step 2: Select multiple PDF files and right click to extract facts.

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. No bugs or crashes found.

##### Test III.C.2.4: Batch File extraction - Non-PDF
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put Non-PDF files into Zotero browser. 

* Step 2: Select multiple Non-PDF files and right click to extract facts.

* Step 3: Check if the user has uploaded fact files to the database and server. 

**Test Results**: No facts extracted nor sent to the database/server.

##### Test III.C.3.4: Batch File extraction - Non-PDF + PDF
# Test on Zotero-factextractor and factExtractor.jar ([ddb3a57] (https://github.com/happybelly/zotero-factextractor/commit/ddb3a57eb2702bbcb80b2bc02f913f9c6956f1cf)) on Mozilla Firefox ([Version 41.0] (https://ftp.mozilla.org/pub/firefox/releases/41.0/win32/en-US/Firefox%20Setup%2041.0.exe)) #

By Lucas on Dec. 18, 2015

## Test I
**Test purpose**: Installation of Mozilla Firefox Version 41.0

**Test Steps**:
* Step 1: Download the Mozilla Firefox Version 41.0.exe.

* Step 2: After installation, open Mozilla Firefox and open the menu.

* Step 3: Open options. Click “Advanced” and then click the “Updates” tab.

* Step 4: Select on "Never check for updates" and restart browser.

**Notes**: This is to prevent automatic updates which hinders with the tests. 

## Test II
**Test Purpose**: Installation of Zotero-factextractor and factExtractor.jar

#### Test II.1.2 - Drag and Drop Installation
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Click "Turn on Fact extractor".

* Step 4: Drag a PDF file to initiate installation of factExtractor.jar and other components.

**Test Results**: Successful installation. Zotero able to install the factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. 

#### Test II.2.2 - Save as Snapshot Installation
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Click "Turn on Fact extractor".

* Step 4: Open a PDF in browser and save as snapshot to initiate the installation.

**Test Results**: Successful installation. Zotero able to install the factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. 

#### Test II.3.2 - "Right Click to extract" installation
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Drag in a PDF file with "Turn on Fact extractor" being off and right click to extract facts to initiate the installation.

**Test Results**: Successful installation. Zotero able to install the factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. 

Note: Only a PDF file to zotero can initiate installation of the factExtractor.jar and other components. Dragging other files will not initiate the installation. Tested with non-PDF files. 

#### Test II.4.2 - False positive 
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Drag a PDF file to zotero browser. Click "X" to not install the fact extractor.

**Test Results**: No installation occurred of factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. No prompt window when non-PDFs were used for initiating installation.

## Test III (User: Anonymous)
**Test Purpose**: Test Zotero-factextractor with **Mozilla Firefox Version 41.0 with internet on.**

#### Test III.A: Drag & Drop Method

##### Test III.A.1.4: Drag & Drop Method - PDF
**Test Steps**:
* Step 1: Click "Turn on Fact extractor" to allow drag & drop.

* Step 2: Drag a PDF file to Zotero-factextractor.

* Step 3: Check if the user has uploaded a fact file to the database and server.

**Test results**: Facts are extracted normally and sent to the database and server and PDf file is stored in zotero folder. No Bugs or crashes found.

**User Experience: When extracting facts from drag & drop, put up a prompt window to notify that its extracting facts.**

##### Test III.A.2.4: Drag & Drop Method - Non-PDF
**Test Steps**:
* Step 1: Click "Turn on Fact extractor" to allow drag & drop.

* Step 2: Drag a non-PDF file (eg. txt file, .html file) to Zotero-factextractor.

* Step 3: Check if the user has uploaded a fact file to the database and server.

**Test results**: Non-PDF file are not extracted and ignored but stored in zotero folder. No Bugs or crashes found.

##### Test III.A.3.4: Extreme Case (Concurrent extraction)
**Test Purpose**: To determine after deleting factExtractor.jar and concurrently extract facts will cause any bugs or crashes. 

**Test Steps**:
* Step 1: Delete the factExtractor.jar in the zotero folder. 

* Step 2: Open the menu and open Options. 

* Step 3: Open Advanced section. Click Network and clear Cached Web Content. Restart Broswer

* Step 4: Drag 2 PDF file into zotero browser concurrently and click Ok when the install prompt window appears. 

* Step 5: Check if the user has uploaded 2 fact files to the database and server.

**Test results**: Both fact files are uploaded to the database and server. No crashes/bugs after this case. 

#### Test III.B: Right to extract facts

##### Test III.B.1.4: Right click to extract facts - PDFs
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put PDF file into Zotero browser. 

* Step 2: Right click the PDF file and extract facts. 

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. The Non-PDF files are not uploaded and ignored. No bugs or crashes found.

##### Test III.B.2.4: Right click to extract facts - Non-PDFs
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put Non-PDF files (e.g. .html files, .txt files and etc) into Zotero browser. 

* Step 2: Right click the Non-PDF file and extract facts. 

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: No facts extracted and sent to database/server. No bugs or crashes.

##### Test III.B.3.4: Extreme case (Concurrent Extraction)
**Test Steps**:
* Step 1: Delete the factExtractor.jar in the zotero folder. 

* Step 2: Open the menu and open Options. 

* Step 3: Open Advanced section. Click Network and clear Cached Web Content. Restart Broswer

* Step 4: Turn off the "Turn on Fact extractor" and put PDF files into Zotero browser. 

* Step 5: Right click and extract the files concurrently and click "Ok" when the installation prompt windows appear. 

* Step 6: Check if the user has uploaded fact files to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. No bugs or crashes after this extraction. 

#### Test III.C: Batch file extraction (Right click to extract)

##### Test III.C.1.4: Batch File extraction - PDF
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put PDF files into Zotero browser. 

* Step 2: Select multiple PDF files and right click to extract facts.

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. No bugs or crashes found.

##### Test III.C.2.4: Batch File extraction - Non-PDF
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put PDF and Non-PDF files into Zotero browser. 

* Step 2: Select multiple Non-PDF files and PDF files and right click to extract facts.

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. The Non-PDF files are not uploaded and ignored. No bugs or crashes found.

**Note**: If the User closes the browser when zotero is extracting facts, the process is cancelled and no facts is sent to database/server.

**User Experience: Can put up a warning window to notify the users not to close browser when extracting facts.**

