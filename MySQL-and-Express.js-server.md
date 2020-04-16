# MySQL Database

The MySQL database is connected to the front-end via the Express.js server.
Express pulls data from the MySQL database and creates a JSON file that is being parsed by the React.js front end.

# How to create Database
1. Run the **PickMeDatabase.sql** file located in the **server** folder.

# How to activate Server.
1. Go to the **index.js** in the **server** folder, and update your MySQL credentials.
lines **10,11,12,13**
  
**host: 'localhost'**

**user: 'root'**

**password: 'root'**

**database: 'PickMe'**

2. Run **npm install** in the **server** folder.
3. Go to the **server** folder via command line and run **node index.js** command.
4. Your server is running on port 4000  **localhost:4000**

5. Now start React.js front-end.