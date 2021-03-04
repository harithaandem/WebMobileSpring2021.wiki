# ICP7

# WEB AND MOBILE PROGRAMMING

## MEAN Stack

## Introduction

This task is about developing a MEAN stack application for Library Management.

## DataBase: Connecting to MongoDB

First, install MongoDB on my local system and create a database where you want to store the data for your application. 
I have used the default local folder for storing the data. 

Using MongoDB Compass, we can access the data and also apply CRUD operations directly from there. 
Steps to Connect: 
* Install MongoDB using https://www.mongodb.com/try/download/community 
* Follow the default steps to install 
* Open the MongoDB folder > Server > 4.4 > bin 
* Double click on mongod.exe to connect to the database
-> Open the MongoDB Compass and enter the connection path that we use in our node(app.js).
-> Click on connect and then we can see the DB and the collections.

![](https://user-images.githubusercontent.com/36616708/109909806-5e93f880-7c6c-11eb-9922-b93ae9b871d9.png)

![](https://user-images.githubusercontent.com/36616708/109909810-618ee900-7c6c-11eb-85b1-90261a4a551c.png)

![](https://user-images.githubusercontent.com/36616708/109910912-bdf30800-7c6e-11eb-8343-bc32b8f5acf4.png)

![](https://user-images.githubusercontent.com/36616708/109909826-681d6080-7c6c-11eb-87df-95ce89348de3.png)

## Node js

Node js is a server-side scripting language and it provides a run time environment for the javascript.
It is built using the Google chrome v8 engine, and it's powerful for server-side scripting.

The node is used to connect to the database and accepts all the requests one-by-one from a client and based 
on the path, the response is sent to the client.

Javascript is single-threaded and is asynchronous. It sends the data in chunks and the user will not wait 
for the complete data to get displayed.

![](https://user-images.githubusercontent.com/36616708/109910904-bb90ae00-7c6e-11eb-9cbc-51ed384d9718.png)

![](https://user-images.githubusercontent.com/36616708/109910916-c0556200-7c6e-11eb-8678-24cca6afcf0c.png)

## Angular Code

### Books
Adding books is done using the details taken from the user and making an API call to add the book to the database.

![](https://user-images.githubusercontent.com/36616708/109911161-2c37ca80-7c6f-11eb-840c-b1f06698219a.png)

![](https://user-images.githubusercontent.com/36616708/109911168-2f32bb00-7c6f-11eb-8716-857e57297c4d.png)

### OUTPUT Screens: 

![](https://user-images.githubusercontent.com/36616708/109911245-4ffb1080-7c6f-11eb-91c2-625c1106c15f.png)

### Edit the Details of the Book

The details of the book are fetched on ngOnInit() lifecycle method and shown to the user and the user can 
edit the details and hit on save to update the details of that book.

![](https://user-images.githubusercontent.com/36616708/109911417-af592080-7c6f-11eb-8e9e-e6d254f11c06.png)

![](https://user-images.githubusercontent.com/36616708/109911423-b2eca780-7c6f-11eb-80a2-f81031c5ce68.png)

![](https://user-images.githubusercontent.com/36616708/109911434-b54f0180-7c6f-11eb-859f-62444b65b733.png)

### Output of Edit screen for books

![](https://user-images.githubusercontent.com/36616708/109911561-ed564480-7c6f-11eb-9f5c-3d3555cae448.png)

![](https://user-images.githubusercontent.com/36616708/109911555-eb8c8100-7c6f-11eb-9b73-1af47eebec65.png)

### Delete a book

Deleting a book is done using the id that is fetched from the URL by matching the params. As id is unique 
the book is deleted using it.

![](https://user-images.githubusercontent.com/36616708/109911768-4cb45480-7c70-11eb-94da-b9821c0e087a.png)

![](https://user-images.githubusercontent.com/36616708/109911830-6b1a5000-7c70-11eb-9721-e61eed050a72.png)

![](https://user-images.githubusercontent.com/36616708/109911841-6eadd700-7c70-11eb-8060-13995365a453.png)


Thank you!!!
