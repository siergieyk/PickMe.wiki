# MySQL Database

The MySQL database is connected to the front-end via the Express.js server.
Express pulls data from the MySQL database and creates a JSON file that is being parsed by the React.js front end.

# How to create Database
1. Run the **PickMeSQLDatabase.sql** file located in the **server** folder.

# How to activate Server.
1. Go to the **server-back-end/app/config/db.config.js** in the **server-back-end** folder, and update your MySQL credentials.
lines **2,3,4,5**
  
**HOST: 'localhost'**

**USER: 'root'**

**PASSWORD: 'root'**

**DB: 'testdb'**

2. Run **npm install** in the **server** folder.
3. Go to the **server-back-end** folder via command line and run **node server.js** command.
4. Your server is running on port 8080, **localhost:8080**

5. Now start react-front-end.