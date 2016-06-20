* what triggers downloading fact_extractor.jar?

Currently, 

======== done below

* hook the pdf selected in zotero with factExtractor -- done On 10/23/2015

* send fact to server?  -- done On 11/23/2015

* download jar and matcher from server -- done On 11/24/2015

* automate the fact extraction -- done on 10/12/2015

* pack and test
-- Things to be considered:

1. download function: success, no internet, internet interruption, not enough disk space, 
2. login info: success, no input username, wrong password, logout and login, multiple users   
3. send facts: success, no internet, internet interruption (More: no local fact file; w/o database record;)  
4. jar: different java version; different os, 32 bits vs 64 bits


-- first round done one 10/26/2015 zotero-factextractor ([4ceedd](https://github.com/happybelly/zotero-factextractor/commit/4ceedd97039431b92225353ab6520365118aaa6a)); fact extractor ([7d5bed](https://github.com/happybelly/fact-extractor-multiple-java-projects/commit/7d5bedfbf7a76b47bdd9701b536336e533b5726d)))

* fixed the problem of path environment by assuming RuleMatcher.json is in the same folder as rule files. When looking for rule files in java code ([693f8cb](https://github.com/happybelly/fact-extractor-multiple-java-projects/commit/693f8cbc52099c891574ee6fbe7b0b458489201f)), look for the parent folder path of RuleMatcher.json + rule file path recorded in RuleMatcher.json

* Potential problems observed:  
    * fact files are named by file name. Conflict when two pdfs have the same name -- solved by using MD5
    * refine jar to remove debug folder. -- Done on Dec. 9