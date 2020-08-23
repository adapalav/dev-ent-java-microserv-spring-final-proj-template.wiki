curl http://localhost:8080/printAllMenuItems

Show All Menu Items in Restaurant Database

/printAllMenuItems - Print all menu items 

Method: GET

URL / Path: http://localhost:8080/printAllMenuItems 
 http://ec2-52-88-192-213.us-west-2.compute.amazonaws.com:8080/spring-proj-template/printAllMenuItems

URL Params

Required: None

Optional: None

Data Params Headers: None

Success Response:

GET command success response: http://localhost:8080/printAllMenuItems

SELECT * from customer_list; 1, Vijay, Adapala, va@gmail.com, adapala, 999-999-9999, 999 First St. 2, Terence, Terence, terence@terence.com, terence, 777-777-7777, 777 Third St. 3, Ilknur, Ilknur, ilknur@ilknur.com, ilknur, 555-555-5555, 555 Fifth St. 8, Hinkmond, Wong, hinkmond@wong.com, hinkmond, 333-333-3333, 333 Ninth St.

Failure Responses:

Connection Failure(One of the scenarios could be when Jetty not running): curl: (7) Failed to connect to ec2-52-88-192-213.us-west-2.compute.amazonaws.com port 8080: Connection refused

No response because of command specific error: (base) admins-MBP-2:~ vijayadapala$ curl http://localhost:8080/spring-proj-template/printAllCustomers {"timestamp":"2020-08-21T23:25:52.409+0000","status":404,"error":"Not Found","message":"No message available","path":"/spring-proj-template/printAllCustomers"}

Error With Incorrect Arguments: This application has no explicit mapping for /error, so you are seeing this as a fallback. Fri Aug 21 16:44:04 PDT 2020 There was an unexpected error (type=Method Not Allowed, status=405). Request method 'GET' not supported

Error sending all keys/values as params: {"timestamp":"2020-08-22T04:17:35.497+0000","status":404,"error":"Not Found","message":"No message available","path":"/"}

Code: 200 Content: { id : 12 } Error Response:

<Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be listed here. It might seem repetitive, but it helps prevent assumptions from being made where they should be.>

Code: 401 UNAUTHORIZED Content: { error : "Log in" } OR

Code: 422 UNPROCESSABLE ENTRY Content: { error : "Email Invalid" }

Sample Call: curl http://localhost:8080/printAllCustomers

Notes: 21st August 2020