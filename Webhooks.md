


### Introduction
Prompto can send information to other applications via Post Notifications, every time the system make an important action such as Create an Invoice, Process a Payment, etcetera; it makes a post with information to a previous stored URL.

The process to activate, use and digest the information is described in this article.

### Register the URL 
In the Prompto application logged as a partner, go to the Menu and choose Webhooks options. Then a screen like the following is presented:

Then fill the data considering:

* URL: is the URL to do the POST request, it must be HTTPS. Localhost is not supported.
* User: the basic authentication user to access the URL, this is needed due to security reasons (described in Security section).
* Password: the basic authentication password to access the URL.

When the information is successfully stored a Key appears on the screen, that key is for secure the body of the request to prove that the information is from our server (described in Security section). The key should look like an UUID, for example, 1e1fe35c-2955-4604-8f1b-18ac4d4ee44b.

### Payload
When an action is triggered and a post notification occurs the body of the request has the following structure:

|Field  |Type  |Description  |
|--- | --- | ---|
|id	|UUID	|id of the request
|timestamp|Number|	date and time of the request
|eventType|String	|type of the event that fired the request
|payload	|Object	|the modified entity

We also sent three headers in the request:

|Header| name	|Description
| --- | --- | --- |
|Authentication|	the header used in Basic Auth to send the user and the password|
|prompto-hash|	header used to send the hashed body using HMAC with SHA-256; with the Key provided in the configuration.|
|Content-Type|	type of the body always be: "application/json"|