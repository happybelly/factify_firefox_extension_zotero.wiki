# Test on Zotero-factextractor and factExtractor.jar ([ddb3a57] (https://github.com/happybelly/zotero-factextractor/commit/ddb3a57eb2702bbcb80b2bc02f913f9c6956f1cf)) #

By Lucas on Dec. 16, 2015

## Test I
**Test Purpose**: Installation of Zotero-factextractor and factExtractor.jar

**by huangxc: please test the case when a user chooses not to install.**

#### Test I.1.1
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Click "Turn on Fact extractor".

* Step 4: Drag a PDF file to initiate installation of factExtractor.jar and other components.

**Test Results**: Successful installation. Zotero able to install the factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. 

#### Test I.2.1
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Click "Turn on Fact extractor".

* Step 4: Open a PDF in browser and save as snapshot to initiate the installation.

**Test Results**: Successful installation. Zotero able to install the factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. 

#### Test I.3.1
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Drag in a PDF file with "Turn on Fact extractor" being off and right click to extract facts to initiate the installation.

**Test Results**: Successful installation. Zotero able to install the factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. 

Note: Only a PDF file to zotero can initiate installation of the factExtractor.jar and other components. Dragging other files will not initiate the installation. Tested with non-PDF files. 

#### Test I.4.1
**Test Steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_ddb3a57.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Drag a PDF file to zotero browser. Click "X" to not install the fact extractor.

**Test Results**: No installation occurred of factExtractor.jar, Rule_INPUT and RuleMatcher.json etc. No prompt window when non-PDFs were used for initiating installation.

## Test II 
**Test Purpose**: Ensure that there are no bugs/errors on the basic functions of Zotero-factextractor. 

#### Test II.A: Drag & Drop Method

##### Test II.A.1.3: Drag & Drop Method - PDF
**Test Steps**:
* Step 1: Click "Turn on Fact extractor" to allow drag & drop.

* Step 2: Drag a PDF file to Zotero-factextractor.

* Step 3: Check if the user has uploaded a fact file to the database and server.

**Test results**: Facts are extracted normally and sent to the database and server and PDf file is stored in zotero folder. No Bugs or crashes found.

##### Test II.A.2.3: Drag & Drop Method - Non-PDF
**Test Steps**:
* Step 1: Click "Turn on Fact extractor" to allow drag & drop.

* Step 2: Drag a non-PDF file to Zotero-factextractor.

* Step 3: Check if the user has uploaded a fact file to the database and server.

**Test results**: Non-PDF file are not extracted and ignored but stored in zotero folder. No Bugs or crashes found.

#### Test II.B: Right click to extract facts

##### Test II.B.1.3: Right click to extract facts - PDF
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put PDF files into Zotero browser. 

* Step 2: Right click the PDF file and extract facts. Apply this step to Non-PDF files (e.g. .html files, .txt files and etc). 

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. The Non-PDF files are not uploaded and ignored. No bugs or crashes found.

#### Test II.C: Batch files extraction (right click to extract)

##### Test II.C.1.3: Batch files extraction (right click to extract) Scenario 1
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put PDF files into Zotero browser. 

* Step 2: Select multiple PDF files and right click to extract facts.

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. No bugs or crashes found.

##### Test II.C.2.3: Batch files extraction Scenario 2
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put PDF files into Zotero browser. 

* Step 2: Select multiple PDF files and non-PDF files and right click to extract facts.

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. Non-PDF files are ignored and no extraction of facts occurred. No bugs or crashes found.

##### Test II.C.3.3: Batch files extraction Scenario 3
**Test Steps**:
* Step 1: Turn off the "Turn on Fact extractor" and put PDF files into Zotero browser. 

* Step 2: Select multiple non-PDF files and right click to extract facts.

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: Non-PDF files are ignored and no extraction of facts occurred. No bugs or crashes found. Only PDF files can be extracted.

#### Test II.D: Batch files extraction 

##### Test II.D.1.3: Batch files extraction (drag & drop method)
**Test Steps**:
* Step 1: Turn on the "Turn on Fact extractor". 

* Step 2: Drag multiple PDF files and place them into the Zotero browser.

* Step 3: Check if the user has uploaded a fact file to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. No bugs or crashes found.

##### Test II.D.2.3: Batch files extraction Scenario 2
**Test Steps**:
* Step 1: Turn on the "Turn on Fact extractor". 

* Step 2: Drag multiple PDF files, non-PDF files and place them into the Zotero browser.

* Step 3: Check if the user has uploaded fact files to the database and server. 

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. Non-PDF files are ignored and no extraction of facts occurred. No bugs or crashes found.

##### Test II.D.3.3: Batch files extraction Scenario 3
**Test Steps**:
* Step 1: Turn on the "Turn on Fact extractor". 

* Step 2: Drag multiple non-PDF files and place them into the Zotero browser.

* Step 3: Check if the user has uploaded fact files to the database and server. 

**Test Results**: Non-PDF files are ignored and no extraction of facts occurred. No bugs or crashes found.

#### Test II.E.1.3: Save as Snapshot

##### Test II.E.1.3: Save as Snapshot Scenario 1
**Test Steps**:
* Step 1: Drag a PDF file to web browser (PDF viewer in webpage).

* Step 2: Select "Save to Zotero as webpage" and right click the saved PDF file on Zotero browser.

* Step 3: Check  if the user has uploaded fact file to the database and server.

**Test Results**: Facts for PDF files are extracted and uploaded to the database and server. No bugs or crashes found.

##### Test II.E.2.3: Save as Snapshot Scenario 2
**Test Steps**:
* Step 1: Drag a non-PDF file (e.g .html file, .txt file and etc) to web browser (PDF viewer in webpage).

* Step 2: Select "Save to Zotero as webpage" and right click the saved non-PDF file on Zotero browser.

* Step 3: Check  if the user has uploaded fact file to the database and server.

**Test Results**: Non-PDF files are ignored and no extraction of facts occurred. No bugs or crashes found.