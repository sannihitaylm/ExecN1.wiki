# A NodeJS+Express application with MongoDB database and deploy it to Heroku.

YouTube link to briefly go over the process: https://youtu.be/tjDmsxDUTYQ

## 1. a) Screenshots to show the running application.
![output](https://user-images.githubusercontent.com/65356966/110710761-4adc1b00-81b3-11eb-8f4d-9bf3f0f7b216.png)
## The /db output
![outout  db](https://user-images.githubusercontent.com/65356966/110710821-634c3580-81b3-11eb-926c-a7b45a98ed52.png)

## b) Screenshots showing app deployed to Heroku. 
![heroku console](https://user-images.githubusercontent.com/65356966/110711019-aefedf00-81b3-11eb-8d4c-8d0481ec101e.png)

![Screen Shot 2021-03-10 at 3 16 17 PM](https://user-images.githubusercontent.com/65356966/110711026-b3c39300-81b3-11eb-9839-554ff3ea6d8c.png)

## 2. This part will briefly explain the database used here which is the MongoDB database.
Firstly, create a free account in MongoDB. Then create a new project like so.
![Screen Shot 2021-03-10 at 3 31 44 PM](https://user-images.githubusercontent.com/65356966/110712234-baeba080-81b5-11eb-99f1-d02e62137630.png)

Create a cluster and here I named it ClusterN1. 
![Screen Shot 2021-03-10 at 3 33 47 PM](https://user-images.githubusercontent.com/65356966/110713037-161d9300-81b6-11eb-9c1a-e26289ff28fc.png)

To go into the database, we have to click on collections. 
![Screen Shot 2021-03-10 at 3 35 36 PM](https://user-images.githubusercontent.com/65356966/110713168-4bc27c00-81b6-11eb-8c27-3582e33eb6b2.png)

To add data into the database we first have to create a database and its collection.
![Screen Shot 2021-03-10 at 3 36 36 PM](https://user-images.githubusercontent.com/65356966/110713230-6b59a480-81b6-11eb-84bb-acaefe73689e.png)

And insert data by clicking on the insert document
![Screen Shot 2021-03-10 at 3 37 19 PM](https://user-images.githubusercontent.com/65356966/110713333-9cd27000-81b6-11eb-937f-ca3ed4730602.png)

To connect to the MongoDB database firstly, we have to click on connect in the overview and then click on connect to the application. Which will bring up a URL that has to be copied into the NodeJS+Express application and changing the password and username.
![Screen Shot 2021-03-10 at 3 40 54 PM](https://user-images.githubusercontent.com/65356966/110713685-2bdf8800-81b7-11eb-94c1-fa007e920821.png)

![Screen Shot 2021-03-10 at 3 39 38 PM](https://user-images.githubusercontent.com/65356966/110713692-2eda7880-81b7-11eb-8dc8-95e5f4d489ef.png)

And finally, this is how the MongoDB console will look like:
![mongo](https://user-images.githubusercontent.com/65356966/110713847-76f99b00-81b7-11eb-9a19-c8f190b43062.png)


