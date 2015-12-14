# Test on new Zotero-factextractor #
by Lucas on 30 Nov.

## Test7
**Test Purpose**: Check installation of Zotero-fact-extractor is able to download Rule_INPUT and RuleMatcher.json automatically.

**Test steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)

* Step 2: Drag **zotero-factextractor_acaa8931.xpi** to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder. 

* Step 3: Drag a PDF file to initiate the creation of Rule_INPUT and RuleMatcher.json files in the zotero.

* Step 4: Drag the **testBatch6.jar** to the zotero folder and check if Rule_INPUT and RuleMatcher.json is created.

**Test results**: Successful installation. Zotero api able to download the 2 files automatically.

## Test8
**Test Purpose**: Check for any errors/bugs when trying to extract facts from zotero (All possible scenarios).

#### Scenario 1: 
Can default user(Anon; No Login) upload a fact file to the database and server respectively.

**Test A**: Drag and Drop Method
* Step 1: Drag a PDF file to Zotero-factextractor.

* Step 2: Check if the user has uploaded a fact file to the database and server.

**Results**: Facts not extracted and not uploaded to database nor the server.

**Test B**: Right click to extract facts
* Step 1: Right click on PDF file in Zotero-factextractor and select extract facts.

* Step 2:  Check if the user has uploaded a fact file to the database and server.

**Results**: Facts extracted and uploaded to server and database. 

**Test C**: Save as Snapshot (PDF)
* Step 1: View PDF in browser and save as snapshot.

* Step 2: Right click on the PDF file in Zotero-factextractor and select extract facts.

**Results**: PDF is saved. Facts are extracted out and uploaded to server and database.

**Test D**: Batch File Extraction
* Step 1: Select multiple PDF files and right click to extract facts.

**Results**: Facts from PDFs are extracted and uploaded into the database and server.


#### Scenario 2:
Can User(Login successful) able to extract facts and upload it to the database and server,

**Test Steps**: Repeat Test A to D.
