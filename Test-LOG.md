# Test on Zotero-factextractor ([4ceedd](https://github.com/happybelly/zotero-factextractor/commit/4ceedd97039431b92225353ab6520365118aaa6a)) and factExtractor ([7d5bed](https://github.com/happybelly/fact-extractor-multiple-java-projects/commit/7d5bedfbf7a76b47bdd9701b536336e533b5726d)) #

By Lucas on Oct. 27, 2015

## Test1  
**Test Purpose**: Installation of Zotero-fact-extractor

**Test steps**:
* Step 1: Create a Firefox profile. Enter firefox.exe -p into the Run Command and create a profile folder.
(profile folder can be found in C:\Users\username\AppData\Roaming\Mozilla\Firefox\Profiles)


* Step 2: Drag zotero-factextractor.xpi to firefox to see if Zotero is successfully installed. If so, then a folder named Zotero (referred to as Zotero data folder) will be created under your profile folder.

* Step 3: Copy testBatch4.jar and Rule_INPUT into Zotero data folder. 

**Test results**: Successful installation.


## Test2  
**Test purpose**: Testing Zotero-Fact-Extractor on profile

#### Test A: (Testing drag-and-drop fact extraction function)

**Test Steps**:
* Step 1: Drag a pdf to Zotero-factextractor. For example, test.pdf

* Step 2: Check if the pdf is in Zotero-factextractor(on browser) and if there is new file named test.pdf_facts.json is created in Zotero data folder/output.

**Test results**: PDF is found in zotero-factextractor and the .json file is created in the output folder.

#### Test B: (Test right-click fact extraction function)

**Test Steps**:
* Step 1: Delete test.pdf_facts.json from last test. Right click test.pdf in Zotero-factextractor , choose “Extract facts”.

* Step 2: Check if a new file named test2.pdf_facts.json is created in Zotero data folder/output.

**Test results**: Facts were successfully extracted and facts.json file is created in output folder.

#### Test C: (Test right-click batch fact extraction function)

**Test Steps**:
* Step 1: Delete test.pdf_facts.json from last test. Drag multiple PDF files into Zotero-factextractor.

* Step 2: Select all the files in Zotero-factextractor and right click to select "Extract Facts".

* Step 3: Check if the respective facts.json file is created for each PDF.

**Test results**: All facts.json is created for each PDF.


## Test3