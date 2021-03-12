### 1. NodeJS+Express application in Webstorm IDE running on localhost.
![Screen Shot 2021-03-12 at 10 33 45 AM](https://user-images.githubusercontent.com/65356966/110983547-bb537b00-831e-11eb-95ee-07a03b3e0cad.png)

![Screen Shot 2021-03-12 at 10 34 19 AM](https://user-images.githubusercontent.com/65356966/110983556-be4e6b80-831e-11eb-8a41-97f354653167.png)

### 2. Moving onto the MongoDB database setup.
Firstly, create a free account in MongoDB. Then create a new project like so.
![Screen Shot 2021-03-10 at 3 31 44 PM](https://user-images.githubusercontent.com/65356966/110712234-baeba080-81b5-11eb-99f1-d02e62137630.png)

### 3. Create a cluster and here I named it ClusterN1. 
![Screen Shot 2021-03-10 at 3 33 47 PM](https://user-images.githubusercontent.com/65356966/110713037-161d9300-81b6-11eb-9c1a-e26289ff28fc.png)

### 4. To go into the database, we have to click on collections. 
![Screen Shot 2021-03-10 at 3 35 36 PM](https://user-images.githubusercontent.com/65356966/110713168-4bc27c00-81b6-11eb-8c27-3582e33eb6b2.png)

### 5. To add data into the database we first have to create a database and its collection.
![Screen Shot 2021-03-10 at 3 36 36 PM](https://user-images.githubusercontent.com/65356966/110713230-6b59a480-81b6-11eb-84bb-acaefe73689e.png)

### 6. And insert data by clicking on the insert document
![Screen Shot 2021-03-10 at 3 37 19 PM](https://user-images.githubusercontent.com/65356966/110713333-9cd27000-81b6-11eb-937f-ca3ed4730602.png)

### 7. To connect to the MongoDB database firstly, we have to click on connect in the overview and then click on connect to the application. Which will bring up a URL that has to be copied into the NodeJS+Express application and changing the password and username.
![Screen Shot 2021-03-10 at 3 40 54 PM](https://user-images.githubusercontent.com/65356966/110713685-2bdf8800-81b7-11eb-94c1-fa007e920821.png)

![Screen Shot 2021-03-10 at 3 39 38 PM](https://user-images.githubusercontent.com/65356966/110713692-2eda7880-81b7-11eb-8dc8-95e5f4d489ef.png)

This is how to URL from MongoDB is to be used in the NodeJS+Express application.
![Screen Shot 2021-03-12 at 10 43 06 AM](https://user-images.githubusercontent.com/65356966/110984275-c4911780-831f-11eb-88a2-ce072fe4f6ed.png)

### 8. And finally, this is how the MongoDB console will look like:
![mongo](https://user-images.githubusercontent.com/65356966/110713847-76f99b00-81b7-11eb-9a19-c8f190b43062.png)

### 9. Next, we come onto the part of deploying this NodeJs+Express application onto Heroku.
### Using the command heroku login, we login to Heroku from the Webstorm Terminal. After which we have to create an application using the command heroku create <name of applicstion>. Here it is named new-heroku-mongo-connection.

![Screen Shot 2021-03-12 at 10 37 58 AM](https://user-images.githubusercontent.com/65356966/110985013-b98ab700-8320-11eb-885a-5a1b34015ef0.png)

### 10. Moving onto the Heroku website, we can see that the application has been created.
![Screen Shot 2021-03-12 at 10 51 07 AM](https://user-images.githubusercontent.com/65356966/110985151-edfe7300-8320-11eb-8f77-d158b9a86344.png)

### 11. After clicking on the application, we then navigate to the Deploy tab where we see an option to connect to Github. After doing so, we can deploy the application to Heroku by clicking on the Deploy branch.

![Screen Shot 2021-03-12 at 10 52 16 AM](https://user-images.githubusercontent.com/65356966/110985556-70873280-8321-11eb-8718-2f2650a03642.png)

![Screen Shot 2021-03-12 at 10 54 03 AM](https://user-images.githubusercontent.com/65356966/110985568-74b35000-8321-11eb-9d87-82e1e437b11b.png)

![Screen Shot 2021-03-12 at 10 54 53 AM](https://user-images.githubusercontent.com/65356966/110985571-7715aa00-8321-11eb-991e-c52c887431a6.png)

![Screen Shot 2021-03-12 at 10 54 36 AM](https://user-images.githubusercontent.com/65356966/110985582-7a109a80-8321-11eb-8a99-ff94504a4e76.png)

### 12. Clicking on the view option will open up our NodeJS+Express application running successfully.

![outout  db](https://user-images.githubusercontent.com/65356966/110710821-634c3580-81b3-11eb-926c-a7b45a98ed52.png)
