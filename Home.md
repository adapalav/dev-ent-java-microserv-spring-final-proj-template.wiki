Add New Customer to Restaurant Database 

/addCustomer - Add single customer

URL / Path:
src/main/java/com/adapalav/finalproj/JDBCController.java

Method:      POST

URL Params
http://localhost:8080/addCustomer
http://ec2-52-88-192-213.us-west-2.compute.amazonaws.com:8080/spring-proj-template/addCustomer

Required:

Optional:

Data Params

<If making a post request, what should the body payload look like? URL Params rules apply here too.>

Success Response:

1. GET command: curl http://localhost:8080/printAllCustomers
SELECT * from customer_list;
1, Vijay, Adapala, va@gmail.com, adapala, 999-999-9999, 999 First St.
2, Terence, Terence, terence@terence.com, terence, 777-777-7777, 777 Third St.
3, Ilknur, Ilknur, ilknur@ilknur.com, ilknur, 555-555-5555, 555 Fifth St.
4, Hinkmond, Wong, hinkmond@wong.com, hinkmond, 333-333-3333, 333 Ninth St.

2. POST (SET) command success response:curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"firstName\": \"Hinkmond\", \"lastName\": \"Wong\", \"email\": \"hinkmond@wong.com\", \"usrName\": \"hinkmond\", \"phoneNo\": \"333-333-3333\", \"address\": \"333 Ninth St.\"}" "http://localhost:8080/addCustomer"
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Content-Length: 15
Date: Fri, 21 Aug 2020 23:56:14 GMT


Failure Responses:

1. Connection Failure(One of the scenarios could be when Jetty not running):
curl: (7) Failed to connect to ec2-52-88-192-213.us-west-2.compute.amazonaws.com port 8080: Connection refused

2. No response because of command error (spring-proj-template should not be part of the command):
(base) admins-MBP-2:~ vijayadapala$ curl http://localhost:8080/spring-proj-template/printAllCustomers
{"timestamp":"2020-08-21T23:25:52.409+0000","status":404,"error":"Not Found","message":"No message available","path":"/spring-proj-template/printAllCustomers"}

Error With Incorrect Arguments:
This application has no explicit mapping for /error, so you are seeing this as a fallback.
Fri Aug 21 16:44:04 PDT 2020
There was an unexpected error (type=Method Not Allowed, status=405).
Request method 'GET' not supported


Code: 200 
Content: { id : 12 }
Error Response:

<Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be liste d here. It might seem repetitive, but it helps prevent assumptions from being made where they should be.>

Code: 401 UNAUTHORIZED 
Content: { error : "Log in" }
OR

Code: 422 UNPROCESSABLE ENTRY 
Content: { error : "Email Invalid" }

Sample Call:
curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"firstName\": \"Hinkmond\", \"lastName\": \"Wong\", \"email\": \"hinkmond@wong.com\", \"usrName\": \"hinkmond\", \"phoneNo\": \"333-333-3333\", \"address\": \"333 Ninth St.\"}" "http://localhost:8080/addCustomer"


Notes:

<This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here.>
