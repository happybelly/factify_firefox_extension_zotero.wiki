For a zotero user that is not Anonymous, and a PDF he has,

 1. if factpub's database has a record that the user has uploaded the PDF, then Zotero won't send the facts file to the server, as it is duplicate.

 2. If factpub's database doesn't have a record for the user and the PDF, then Zotero will send the facts file to the server, even though it maybe duplicate with other people's uploads. The facts file will named as checksum_x.json where the suffix "_x" is to make sure the facts file won't overwrite anything in the server. The user and the PDF will be recorded in the database as well.

For a zotero user that is Anonymous, and a PDF he has, zotero will always send the facts file to the server, which will also keep a record in the databse