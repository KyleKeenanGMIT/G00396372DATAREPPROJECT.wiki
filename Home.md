Welcome to the G00396372DATAREPPROJECT wiki!

Guiness World Record App - Made by Kyle Keenan.

Features a login page at the start, must login or register to continue. All users are saved to Mongo DB with encrypted passwords.
You are unable to access any other pages of the website until login/register are completed due to private routing. If you would like to user an existing user login: user: kkeenan16@gmail.com pass: kyle12345
![image](https://github.com/KyleKeenanGMIT/G00396372DATAREPPROJECT/assets/80960555/d528df7a-3214-4da8-a284-375956eb063f)


When login is sucessful user can go to view existing records, this will show the records gathered from my chosen API and records created by the user which are saved to Mongo db.
![image](https://github.com/KyleKeenanGMIT/G00396372DATAREPPROJECT/assets/80960555/f6b7d5d9-8b01-4e45-bb14-563a3ee25269)



User can also go to the create page to create a new record using the title and description, this will also upload and be saved to Mongo db, when going back to the view page it will appear there.
![image](https://github.com/KyleKeenanGMIT/G00396372DATAREPPROJECT/assets/80960555/7c185e44-f67d-4503-93ad-0a81f1455db2)
![image](https://github.com/KyleKeenanGMIT/G00396372DATAREPPROJECT/assets/80960555/b3db5979-25f7-4bdb-8e9a-f7c3b55eca2c)



There will be a edit & delete page, allowing the user to update existing records with new info. This will also change on the Mongo DB same goes for delete, if the user deletes and existing record it will also delete on the DB.
![image](https://github.com/KyleKeenanGMIT/G00396372DATAREPPROJECT/assets/80960555/9c300064-0d29-49cc-85ca-3c72b1a18e17)


To run the code you must open a cmd prompt and cd into the project folder, [npm install] is used to install my existing dependecies - for running the server open the intergrated terminal in vs code
by right clicking on the server folder > open integrated terminal. then type node server.js to run the server, 
this will connect up with the mongo db database also. To run the client go back to the cmd prompt and type npm start, will open up a browser window with the inital login page.
