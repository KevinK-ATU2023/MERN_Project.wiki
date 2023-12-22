# Welcome to my MERN based web application
This project is basically a movie/tv show watchlist tracker. I will describe how to transverse/use the web application now.

## Run Application and Server
To get the application up and running in your local machine, run these commands in sequential order:
1. "git clone https://github.com/KevinK-ATU2023/MERN_Project.git"
2. "cd MERN_Project"
3. "npm install"
4. "npm start"
5. Open a new command prompt/terminal in the same directory and run this command: "cd back-end"
6. You might need to run "npm install" and then after that run "node server.js"
6. The web application and the server should be running now. Enjoy the web application

## Home Page 
At first it may not look like much. Use the **search box in the top right** to search for a certain movie/tv show

![Screenshot_2](https://github.com/KevinK-ATU2023/MERN_Project/assets/123953921/8ee29fe9-fe45-4078-b214-d37f743b4d73)

Results related to your search will appear. **Double Click** any of the movies/tv shows to add it to your watchlist

![Screenshot_1](https://github.com/KevinK-ATU2023/MERN_Project/assets/123953921/906f353f-2e87-480d-b659-c53af71355f8)

That's all the functionality for this page, very basic and easy to use

## WatchList Page
When going into this page, it will automatically load and preview all the movies/tv shows you've watchlisted

![Screenshot_3](https://github.com/KevinK-ATU2023/MERN_Project/assets/123953921/a0af0c54-033a-4229-bfbd-f4cfde735e95)

That's all for the Watchlist page, onto the account page

## Account Page 
This page will allow you to create an account or sign into an existing account.

On load the page will tell you whether you are signed in or not

### Example of signed out

![Screenshot_4](https://github.com/KevinK-ATU2023/MERN_Project/assets/123953921/ad7dfc25-0ac9-41cc-a3e8-b11cdabcddb0)

### Example of signed in

![Screenshot_5](https://github.com/KevinK-ATU2023/MERN_Project/assets/123953921/bd128289-1e3a-49e3-9705-597ba210522e)

To create an account, simply enter a first name and last name that isn't in the database.

To sign in, enter a first name and last name that is in the database. Doing so will get watchlist items that was saved on that account previously

_**If you have selected some movies/tv shows to be in your temporary watchlist and created an account, the watchlist items will transfer into the new account**_

# Thanks for reading. Hope you enjoy my web application.