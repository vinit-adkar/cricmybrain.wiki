# Server Setup

1. Install git and clone github repo

2. Install MongoDB on your platform
   Linux - https://docs.mongodb.org/manual/administration/install-on-linux/
   Mac - https://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/
   Windows - https://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/

3. Install Node.js on your platform
   https://nodejs.org/en/download/

4. Start mongod in a terminal/command-prompt
   (or)
   Start mongod in daemon mode using mongod --fork --logpath logpath/logfileName.log
   By default mongod starts on port 27027

   List of mongod command line options - https://docs.mongodb.org/manual/reference/program/mongod/

4. Run server from repo

   * npm install
   * npm install -g nodemon
   * npm start (or) nodemon bin/www ( **Note** : Do not use node server.js, port is defined in www file)

   Once server starts should be able to point to localhost in browser and see login page.

**Adding Matches to Database**

This wiki gives command line instructions, you can use [RoboMongo](https://robomongo.org/) if more accustomed with a GUI

In command prompt/terminal run mongo command. This should start a mongoshell

   * show dbs
   * use cricmybraindb

Now use the matchesipl2016_LocalServerTimezone.json , copy file data and insert in db using

* db.matches.insert($CopiedJSONString)

**Adding Admin User**

Signup a user and give admin privileges to the user by the following command in mongo shell
Lets say user created is admin@gmail.com

* db.users.update({"local.email":"admin@gmail.com"},{$set:{"local.admin":"true"}})

**Copy Remote Server DB to Local DB**

Currently on cricmybrain production server, createBackup script take DB backup using mongodump and stores it in a zip file. Following are the steps to copy remote DB to local DB

1. Copy Zip file from remote to local using SCP or WinSCP on windows
2. Unzip the backup file
3. Move every file to "dump" folder
4. Run following command
   mongostore -h 127.0.0.1 -d cricmybraindb

You can use db.copydatabase() command in mongo shell (https://docs.mongodb.org/manual/reference/method/db.copyDatabase/)


    