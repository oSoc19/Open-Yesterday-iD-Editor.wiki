Here are my findings concerning the upload of pictures to WikiMedia.
WikiMedia runs on MediaWiki, so we can use the MediaWiki API.
* Docs: https://www.mediawiki.org/wiki/API:Main_page
* WikiMedia Commons API Endpoint: https://commons.wikimedia.org/w/api.php

Here's the step-by-step instructions to upload pictures to WikiMedia.
1. Authenticate/Login. We fall under the "bot" (non interactive tool) category, so we must use the "login" method described [here](https://www.mediawiki.org/wiki/API:Login).
   1. On our WikiMedia account, generate a "bot" login & password credential. These are secret and shouldn't be committed to the GitHub.
   2. [Fetch a Login token](https://www.mediawiki.org/wiki/API:Tokens) (use type=login)
   3. Send the request by passing our bot username, password and the login token retrieved in the previous step.
2. [Fetch a Login token](https://www.mediawiki.org/wiki/API:Tokens) (use `type=csrf` or just don't pass a type since `csrf` is the default)
3. [Send our image uploading request](https://www.mediawiki.org/wiki/API:Upload#Example_1:_Upload_a_local_file_directly). The file will need to be encoded as `multipart/form-data`. The server's response will give us the link to our image.

I think that's it. This all needs to be tested programmatically of course. The API is **very** well documented so we shouldn't run into any other issue!