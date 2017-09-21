Welcome to the MessaingApp wiki!

Homework 01

Git repo for mobile app:
https://github.com/pparab2017/MessaingApp

Git repo for Web app and api:
https://github.com/pparab2017/inclass01

website:
http://ec2-13-59-39-123.us-east-2.compute.amazonaws.com/
username: admin@test.com 
Password: test

Postman:
https://github.com/pparab2017/inclass01/tree/master/app/data/Postman_homework01

DB Schema:
We have the below tables:
1)	User 
2)	Messages 


Design Concepts: 
We have used PHP to create the API’s and hosted them on the AWS EC2
Below are the api’s
1)	/api/getAllMessages
2)	/api/login
3)	/api/signup
4)	/api/getMessagesByRegion/{region}
5)	/api/createNewMessage
6)	/api/deleteMessage/{id}
7)	/api/setMessageAsRead/{id}
8)	/api/setMessageAsUnlock/{id}
9)	/api/getAllUsers

Mobile app: We created the app using Android, which is consuming this API’s and 
The user is authenticated using JWT tokens which is maintained in the shared preferences. 





