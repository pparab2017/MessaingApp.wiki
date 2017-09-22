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

<table name="Messages" idMethod="native" phpName="Messages">
    <column name="id" phpName="Id" type="INTEGER" primaryKey="true" autoIncrement="true" required="true"/>
    <column name="fromID" phpName="Fromid" type="INTEGER"/>
    <column name="toID" phpName="Toid" type="INTEGER"/>
    <column name="time" phpName="Time" type="TIMESTAMP"/>
    <column name="region" phpName="Region" type="VARCHAR" size="300"/>
    <column name="Content" phpName="Content" type="VARCHAR" size="3000"/>
    <column name="msgRead" phpName="Msgread" type="CHAR" sqlType="enum('READ','NEW')" defaultValue="NEW"/>
    <column name="msgLock" phpName="Msglock" type="CHAR" sqlType="enum('LOCK','UNLOCK')" defaultValue="LOCK"/>
    <foreign-key foreignTable="User" name="fk_from_Id">
      <reference local="fromID" foreign="id"/>
    </foreign-key>
    <foreign-key foreignTable="User" name="fk_to_id">
      <reference local="toID" foreign="id"/>
    </foreign-key>
    <index name="fk_from_Id_idx">
      <index-column name="fromID"/>
    </index>
    <index name="fk_to_id_idx">
      <index-column name="toID"/>
    </index>
    <vendor type="mysql">
      <parameter name="Engine" value="InnoDB"/>
    </vendor>
  </table>
  
  <table name="User" idMethod="native" phpName="User">
    <column name="id" phpName="Id" type="INTEGER" primaryKey="true" autoIncrement="true" required="true"/>
    <column name="email" phpName="Email" type="VARCHAR" size="255" required="true"/>
    <column name="hash" phpName="Hash" type="VARCHAR" size="255" required="true"/>
    <column name="fname" phpName="Fname" type="VARCHAR" size="255"/>
    <column name="lname" phpName="Lname" type="VARCHAR" size="255"/>
    <column name="gender" phpName="Gender" type="CHAR" sqlType="enum('FEMALE','MALE')"/>
    <column name="age" phpName="Age" type="INTEGER" required="true"/>
    <column name="weight" phpName="Weight" type="INTEGER" required="true"/>
    <column name="address" phpName="Address" type="VARCHAR" size="255"/>
    <column name="created_at" phpName="CreatedAt" type="TIMESTAMP"/>
    <column name="updated_at" phpName="UpdatedAt" type="TIMESTAMP"/>
    <unique name="email_UNIQUE">
      <unique-column name="email"/>
    </unique>
    <vendor type="mysql">
      <parameter name="Engine" value="InnoDB"/>
    </vendor>
  </table>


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

Video Link:
https://youtu.be/mxmA1qO1sNA



