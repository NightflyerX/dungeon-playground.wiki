Welcome to the Dungeon-Playground wiki!

Requirements:

* PHP 7.1
* mySQL any newer Version

Installation:

* Download the content of the dungeon.zip to your computer and extract it.
* Create a new database on your server
* Edit the database access in the "dbconnect.php"-file, optionally change the SALT-constant.
* Open the "login.php" and edit the SECURITY_CODE-constant. You (and your friends) will need this code to make a new account.
* Open the "security.php" and change the "__ABSOLUTE_URL__"-constant to the server address where you will upload the scripts.
* Upload the scripts and import the sql-file to your database. You are done.