* hook the pdf selected in zotero with factExtractor -- done On 10/23/2015

* send fact to server? 

* automate the fact extraction -- done on 10/12/2015

* pack and test -- done one 10/26/2015 zotero-factextractor ([33925a6](https://github.com/happybelly/zotero-factextractor/commit/33925a68b6be0700e832d417a52b214d1a4aec4b), [f849a7](https://github.com/happybelly/zotero-factextractor/commit/f849a78768eba35869c98ff2238728b939dd3e2e)); fact extractor ([693f8cb](https://github.com/happybelly/fact-extractor-multiple-java-projects/commit/693f8cbc52099c891574ee6fbe7b0b458489201f), [65db67](https://github.com/happybelly/fact-extractor-multiple-java-projects/commit/65db67fcfdb5f52d1204dd50908a369073c38fc0))

    * fixed the problem of path environment by assuming RuleMatcher.json is in the same folder as rule files. When looking for rule files in java code ([693f8cb](https://github.com/happybelly/fact-extractor-multiple-java-projects/commit/693f8cbc52099c891574ee6fbe7b0b458489201f)), look for the parent folder path of RuleMatcher.json + rule file path recorded in RuleMatcher.json

* Potential problems observed:  
    * fact files are named by file name. Conflict when two pdfs have the same name
    * refine jar to remove debug folder