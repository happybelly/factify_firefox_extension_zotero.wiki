
* Cosmetics for downloading fact_extractor.jar

Currently, once the downloading process is triggered, it downloads in the background. The user doesn't know when the downloading finishes. A downloading process bar would be great. Another question is during the downloading, the user may trigger another downloading process. The later Jar may over-write the previous one while the previous one is running. How to prevent this?

* Dependence on NginX.

Currently, NginX is on IP address but not factpub.org and Zotero-factextractor uses NginX. If we change the server from one IP to another IP, factput.org will be ok, but Zotero-factextractor will be down. As said, every time we change the server IP we need to modify the source code of Zotero-factextractor to send XMLHttpRequest to the new IP.

* Zotero ID vs factpub ID?

* Can a user know what facts are extracted? where is the right place to store facts, zotero data folder or temp? How about duplicate facts? 

* Detecting Java version? Detecting updates?

* Firefox signature

After Firefox 42(?), all firefox add-ons need to be signed, otherwise a user can't install the add-on. A workaround is to ask users to change firefox setting: about:config => set xpinstall.signatures.required to false. 

* Logging on the server

The server (GO application) used to use database to record the uploading info. Now that the database functions were removed, we need to write to logs about who uploads what facts, which create which pages.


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