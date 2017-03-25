Welcome to the retail-rest wiki!
Welcome to the myretail-rest wiki! (Have to update the Content as it is just a Copy paste from a Word Document)
My Retail API how to run? (This document applies on retail-rest.zip folder)

There is one more zip attached myretail-rest.zip (Purpose to make this project was to demonstrate all the latest feature of REST services, Latest Spring Boot features, HATEOS, And using out of the box services provided by Spring, Pagination, Page View etc. Used repositories so that If in near future we want to change MongoRepository to JPA repository we can easily do that without doing much changes.)


Assumptions:
JDK 8 is installed
Unzip utility is installed
Latest maven is installed
A mongo db instance is running and accessible
Only findById (Get request /products/{productId}) in product Rest Service will aggregate merchant data from merchant Service.
Due to Time Constraint I was not explaining much here in the Doc, but for any further clarification I am available to explain this on Skype (atultiwariatul)

1. Download retail-rest.zip .
2. unzip retail-rest.zip folder
3. cd retail-rest
4. ensure maven is installed.
5. Locate mongo-config.properties under main\java\resources and change mongouri as per your mongodb server and port.
6. Change db.name too if you want different database (Default is Retail).
7. Execute mvn clean install which will build the application  and run all the Test Cases . Two Tests will fail due to;
a. testFindMerchantDetails(MerchantServiceTest) will fail bcz merchantId Does not exists yet in the system.
b. testFindProductById(ProductServiceTest) will fail because productId decalred in TestClass does not exists till now. 
8. After execution of mvn clean install you will notice in your mongodb 
a. DB Retail is created.
b. Collection products is created with one record.
c. Collection merchants is created with one record.
9. Execute mvn spring-boot:run from same location.

10. Embedded tomat container should be running with below mention INFO level message “2016-06-06 02:30:14.460  INFO 28190 --- [           main] c.a.r.configs.RetailApplicationConfig    : Started RetailApplicationConfig”.
11. Open Browser and hit url http://localhost:8080/swagger-ui.html
12.  You should be seeing below image
![](https://github.com/atultiwariatul/retail-rest/blob/master/retail-rest/img/8MXQa7.png)

merchant-rest-controller: merchant rest controller is a Rest Service (which is hosted by http://api.merchants.target.com) from which we will get the merchant data by providing merchantId. This service is only exposing one operation GET (Since It’s running on our local system; url will be http://localhost:8080/merchants/{merchantId}  This URL can be controller through rest.merchant.url defined in application.properties).

If above mentioned service is down than RETRY will be done for 5 times by products Service.

Product Service will only need to call this service to get the Merchant details while displaying the Product.
This Service is only ment to demonstrate that how to consume another webservice and how to aggregate the data by consuming different sevices and Showing somewhere else after combining with other Data. I didn’t fetched price information (As per initial requirement given as Case Study)because that didn’t seems to be logical.
How It will work:
1. Click on merchant-rest-controller which will look like below picture, there is a input box called merchantId: we have to insert merchantId to get the merchantDetails from back-end (Use the _id of the data inserted in merchants collection when Test Cases were executed first time). 
2. Click button “Try it out” It will give you the merchant details  from mongodb.
![](https://github.com/atultiwariatul/retail-rest/blob/master/retail-rest/img/ptb4eY.png)


Retail-rest-controller: This Rest Controller will host products services with below mentioned operations 
GET,PUT,POST,OPTIONS.

Services hosted by this Rest Controller will be similar to the below images
![](https://github.com/atultiwariatul/retail-rest/blob/master/retail-rest/img/1QMy0f.png)

1. service is to get all the details with GET Request.
2. POST request under /products collection which will create a new collection under products. 
3. Sample request will be 
{
  "category": {
    "categoryId": 2,
    "categoryName": "string",
    "description": "string"
  },
  "details": {
    "description": "string",
    "imageUrl": "string"
  },
  "dimension": {
    "height": 4,
    "length": 5,
    "unit": "INCH",
    "weight": 2,
    "width": 1
  },
  "displayName": "string",
    "merchantId": "575540283004093d4050e80f",<- From merchants collection
    "merchantName": "string",
    "productId": "string"
  },
  "merchantId": "string",
  "pricing": {
    "currency": "USD",
    "currentPrice": 0,
    "discountPercentage": 0,
    "listPrice": 0
  },
  "productId": "string",
  "shipping": {
    "capacity": "string"
  },
  "tags": [
    "string"
  ],
  "version": 0
}
4. GET Request for /products/{productId} which will get a particular Resource specified by productId under products collection.
5. PUT Method on document defined by {productId} under collection /products
Sample request data
{
  "category": {
    "categoryId": 2,
    "categoryName": "category name 2",
    "description": "this is description"
  },
  "details": {
    "description": "string",
    "imageUrl": "string"
  },
  "dimension": {
    "height": 4,
    "length": 5,
    "unit": "INCH",
    "weight": 2,
    "width": 1
  },
  "displayName": "string",
    "merchantId": "575540283004093d4050e80f",
    "merchantName": "string",
    "productId": "string"
  },
  "merchantId": "string",
  "pricing": {
    "currency": "USD",
    "currentPrice": 0,
    "discountPercentage": 0,
    "listPrice": 0
  },
  "productId": "string",
  "shipping": {
    "capacity": "string"
  },
  "tags": [
    "string"
  ],
  "version": 0
}