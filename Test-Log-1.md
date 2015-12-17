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

#### Test A.1.1: (Testing drag-and-drop fact extraction function)

**Test Steps**:
* Step 1: Drag a pdf to Zotero-factextractor. For example, test.pdf

* Step 2: Check if the pdf is in Zotero-factextractor(on browser) and if there is new file named test.pdf_facts.json is created in Zotero data folder/output.

**Test results**: PDF is found in zotero-factextractor and the .json file is created in the Output folder.

#### Test B.1.1: (Test right-click fact extraction function)

**Test Steps**:
* Step 1: Delete test.pdf_facts.json from last test. Right click test.pdf in Zotero-factextractor , choose “Extract facts”.

* Step 2: Check if a new file named test2.pdf_facts.json is created in Zotero data folder/output.

**Test results**: Facts were successfully extracted and facts.json file is created in output folder.

#### Test C.3: (Test right-click batch fact extraction function)

**Test Steps**:
* Step 1: Delete test.pdf_facts.json from last test. Drag multiple PDF files into Zotero-factextractor.

* Step 2: Select all the files in Zotero-factextractor and right click to select "Extract Facts".

* Step 3: Check if the respective facts.json file is created for each PDF in the Output folder.

**Test results**: All facts.json is created for each PDF.

#### Test D.4: (Test save-as fact extraction function)

**Test Steps**:
* Step 1: Open a pdf in firefox, then click “save to Zotero as web page (with snapshot)”. 

* Step 2: Check if a pdf is saved into Zotero-factextractor and check if a facts.json file is created for the pdf in the Output folder. 

* Step 3: Repeat Step 1 and 2. Instead of saving with snapshot, test “save to Zotero as web page (without snapshot)”

**Test Results**: PDF is saved when clicked “save to Zotero as web page (with snapshot)” but no facts.json file is created.  
No PDF file is saved in the storage folder in Zotero folder but appears in the Zotero browser when clicked “save to Zotero as web page (without snapshot)”. No facts.json file is created too.

## Test3
**Test Purpose**: Test conflicts between Zotero and Zotero-factextractor.

#### Test A.1.2

**Test Steps**:
* Step 1: Create a new firefox profile and install Zotero.

* Step 2: Drag Zotero-factextractor to the firefox (copy testBatch4.jar and Rule_INPUT into the Zotero folder) to see if Zotero-factextractor works.

**Test Results**: Zotero-factextractor is still functional and working properly.

#### Test B.1.2

**Test Steps**:
* Step 1: Create a new firefox profile and install Zotero.

* Step 2: Delete Zotero (from firefox->AddOns->Extensions->Zotero Remove)

* Step 3: Drag Zotero-factextractor to the firefox (copy testBatch4.jar and Rule_INPUT into the Zotero folder) to see if Zotero-factextractor works

**Test Results**: Zotero-factextractor is still functional and working properly.

## Test4

**Test purpose**: Test for any false positive. (facts.json created when adding different file format)

**Test Steps**:
* Step 1: Create a new firefox profile and install Zotero-factextractor and copy testBatch4.jar and Rule_INPUT into the Zotero folder.

* Step 2: Drag in different files with different file format. For example, a .txt file.

* Step 3: Check if there is any facts.json file in the Zotero output folder for the respective file format. 

**Test Results**: There is no facts.json file created for .txt format, .html format.

#### Abnormalities

**Purpose**: This section are for pdf files that are tested and facts.json do not appear in the Zotero Output folder.

**File names**:
* 2a8v96.pdf:  
_standard, _standard_rawtext and _new_paragraphs appeared in debug but facts.json file did not appear in the output folder.

* c-1-introduction-to-programming-and-the-c-language.pdf:  
_standard, _standard_rawtext and _new_paragraphs appeared in debug but facts.json file did not appear in the output folder.

**Causes of Abnormalities (checked by huangxc)**  
The above two files are too large with >100 pages, and overflow the memory.


## Test5

**Test Purpose**: Debugging the pdf files that do not have .facts.json appear in the output file.

**Test Steps**:
* Step 1: Open Command Prompt. Copy testBatch4.jar and Rule_INPUT into another folder.

* Step 2: On cmd, open directories (cd Path) to the folder. Then run, java -jar testBatch4.jar filename output Rule_INPUT/RuleMatcher.json debug/debug


## Test6

**Test Purpose**: Repeat Test2 on new Zotero extension. (Module extraction and module sending)

**Test Steps**:
* Step 1: Download the new Zotero API. (zotero-factextractor-f5da8d4) and copy testBatch4.jar and Rule_INPUT into Zotero data folder.

* Step 2: In Zotero on broswer. Go to Setting->preference->Advanced->General->Debug Output Logging -> Enable. 

* Step 3: Perform test 2 and Observe the Debug Output Logging and the server if the files have been extracted and sent to the server.

**Test Results**: Results are similar to test 2 with the batch fact extraction function working too and the extracted facts are sent to the server accordingly. 


