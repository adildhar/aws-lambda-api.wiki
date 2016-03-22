**aws-lambda-api**

****This Lambda function is used to get item values from Dynamodb table which is integrated with Amazon API Gateway. By invoking API url the lambda functions gets the item value.****

**1). Create the Dynamodb Table. I created a basic table for demo.**
![dyn1](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/dyn1.JPG)
![dyn2](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/dyn2.JPG)

**2) Create a Lambda Function for item values from DynamoDB table.** 
![lamda code snapshot](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/lamda-code1.JPG)

For the code, use link.
[Lambda Function Code](https://github.com/adildhar/aws-lambda-api/blob/master/index.handler)

Use the following for function fields
![Define lambda](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/lamda-code2.JPG)

Test the Lambda function, Click Action -> Configure test event
![test event](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/lamda-code3.JPG)

You should see successful with key value pulled from dynamodb, if steps are followed correctly.
![lamba-result](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/lamda-code4.JPG)

**3). Create api using Amazon API gateway.**

![api1](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/api1.JPG)

Create Method

![api2](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/api2.JPG)

Select Post

![api3](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/api3.JPG)

In Post method setup, integrate the lambda function

![api5](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/api5.JPG)

Deploy API

![api6](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/api6.JPG)

Once API is deployed, you will get the invoke URL

![api4](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/api4.JPG)

4). Use Chrome postman REST client plugin for invoking the lambda function using api url

![pm1](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/pm1.JPG)


![pm2](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/pm2.JPG)


![pm3](https://github.com/adildhar/aws-lambda-api/blob/master/wiki-images/pm3.JPG)

