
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

We also send three headers in the request:

|Header| name	|Description
| --- | --- | --- |
|Authentication|	the header used in Basic Auth to send the user and the password|
|prompto-hash|	header used to send the hashed body using HMAC with SHA-256; with the Key provided in the configuration.|
|Content-Type|	type of the body always be: "application/json"|

For example:

```json
{
    "id": "2f3a48a9-cf3a-499c-b645-e2f62bfe7bf5",
    "timestamp": 1518647730400,
    "eventType": "INVOICE_PAID",
    "payload": {
    			"invoice": {
    			"_id": "2f3a48a9-cf3a-499c-b645-e2f62bfe7bf5",
    			"createDate": 1518647741882,
    			"partnerId": "31e58ae4-0c33-416e-8ebe-0ba6f0f68a3e",
    			"branchId": null,
    			"sandbox": false,
    			"fromDate": 1518647730400,
    			"toDate": 1518647730400,
    			"expires": 1818129731000,
    			"amount": 200.0,
    			"tax": 0.0,
    			"discount": 0,
    			"interest": null,
    			"others": 0,
    			"grandTotal": 200.00,
    			"currency": "USD",
    			"status": "UNAPPROVED",
    			"purchaseOrder": null,
    			"description": "An awesome service",
    			"concept": "INITIAL_PAYMENT",
    			"productReferenceId": null,
    			"productType": "SUBSCRIPTION",
    			"masterInvoice": null,
    			"retries": null,
    			"paymentNumber": 1,
    			"paidDate": null,
    			"paymentMethodId": null,
    			"dueDate": 1818129731000,
    			"owner": "8db417de-b200-490a-b067-b93675d24a16",
    			"ownerEmail": "eduardo.rodriguez@ksquareinc.com",
    			"metadata": null,
    			"paymentMethodType": null,
    			"company": "Las pelotas de Carey"
    		}
    }
}
```

And the header (HMAC-SHA26 of the previous example with the key _secret_):

```
Authentication: dXNlcjpwYXNzd29yZA==
prompto-hash: 006c96caa1add9c38fc329e477a48523389a2b321e73e2d380ec23c7017f21b0
Content-Type: application/json
```

### Available events

|Type	|Description|
| --- | --- |
|SUBSCRIPTION_CREATED|	When an user is suscribed to a plan but the initial payment is not completed |
|SUBSCRIPTION_STARTED|	When a plan starts by paying the initial payment.|
|SUBSCRIPTION_CANCELED|	When a susbcription is canceled.|
|SUBSCRIPTION_DELINQIENT	| When the payment colud not be completed after the grace period.|
|INVOICE_CREATED|	 When an invoice is created (but not paid)|
|INVOICE_CANCELED|	When an invoice is canceled (if the invoice is paid, it cannot be canceled)|
|PAYMENT_SUCCESFUL|	When an invoice is paid.|

### Security
For security reasons you have to protect your webhook URL with Basic Authentication, this credentials are configured in the Webhooks section of Prompto (described before).

To check the integrity of the request body, we provide you a secret key. This key is used to hash the entire body using the HMAC with SHA-256 algorithm and the resulting hash is sent to you in the prompto-hash header of the request.

Is strongly recomended that you check the header hash against your own generated hash using the provided key, if they dont match, consider to drop the request. This mechanisim prevents data injection to your system.
