##Uploading

To upload a file using API, send a GET request to /upload/stage. This will return a JSON object of `{"ticket": "ticket_hash"}`. Once this hash is available to you, uploading can take place. 

You can upload by sending POST requests to /upload/:ticket_hash. While uploads are ongoing, you can get the status of an upload by sending GET requests to /upload/check/:ticket_hash. 

To be continued. 