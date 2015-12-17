# Test on new Zotero-factextractor Version acaa8931 #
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
Can default user (Anon; No Login) upload a fact file to the database and server respectively.

**Test A.2**: Drag and Drop Method
* Step 1: Drag a PDF file to Zotero-factextractor.

* Step 2: Check if the user has uploaded a fact file to the database and server.

**Results**: Facts not extracted and not uploaded to database nor the server.

**Test B.2**: Right click to extract facts
* Step 1: Right click on PDF file in Zotero-factextractor and select extract facts.

* Step 2:  Check if the user has uploaded a fact file to the database and server.

**Results**: Facts extracted and uploaded to server and database. 

**Test C.2**: Save as Snapshot (PDF)
* Step 1: View PDF in browser and save as snapshot.

* Step 2: Right click on the PDF file in Zotero-factextractor and select extract facts.

**Results**: PDF is saved. Facts are extracted out and uploaded to server and database.

**Test D.2**: Batch File Extraction
* Step 1: Select multiple PDF files and right click to extract facts.

**Results**: Facts from PDFs are extracted and uploaded into the database and server.


#### Scenario 2:
Can User (Login successful) able to extract facts and upload it to the database and server.

**Test Steps**: Repeat Test A to D.

**Results from Test A.2**: Unsuccessful. Facts not extracted and not uploaded to database nor the server.

**Results from Test B.2**: Facts extracted and uploaded to server and database with ownership name being the Username of the user.

**Results from Test C.2**: PDF is saved. Facts extracted and uploaded to server and database.

**Results from Test D.2**: Facts from PDFs are extracted and uploaded into the database and server. 

Note: Signed-in users can't upload the same file twice. If there is a similar PDF file that has been uploaded before then the current fact file wont be uploaded. 

#### Scenario 3:
Can User (login failure; logout success) still upload facts to the database and server?
* Ownership: Anonymous.

**Test Steps**: Repeat Test A.2 to D.2.

**Results from Test A.2**: Unsuccessful. Facts not extracted and not uploaded to database nor the server.

**Results from Test B.2**: Facts extracted and uploaded to server and database.

**Results from Test C.2**: PDF is saved. Facts extracted and uploaded to server and database.

**Results from Test D.2**: Facts from PDFs are extracted and uploaded into the database and server. 

#### Scenario 4:
Fact files exist in the database and server.
* Ownership: Anonymous
* Tested Test A.2 to D.2

**Test Results**: Facts extracted from the similar PDF will still be uploaded to the server and database with the name of the file ending with _1 in increment.

#### Scenario 5:
Fact files exist in the database and server.
* Ownership: User
* Tested Test A.2 to D.2

**Test Results**: Facts will be extracted and will be sent to the database and the server provided the user had not uploaded the same fact file before. If the user has uploaded the same fact file before then the file will not be sent to the database nor the server. 