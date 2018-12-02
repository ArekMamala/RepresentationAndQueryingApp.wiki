Arkadiusz Mamala
G00349088
Representation And Querying Project 

Marflix
Marflix is a an angular 6 application consisting of 5 components 
1.Home-page
2.movies
3.post-create
4.post-details
5. post-edit
Also consists of server.js file and a services component the application uses 27 images in its lab for background/movies/header/footer...etc.

in cmd add in => 
npm install --save @angular/material @angular/cdk @angular/animations


HomePage =>
The home page consists of a few things the Marflix logo across the top with the navigating buttons underneath that to go to the different pages in the application. After that we have a background image with a slogan on it and a footer at the bottom of the page.

RegisterUser (post-create)=>
Has the Marflix logo across the top with the navigation buttons underneath. then there is a background image and on top of that image there is Attributes a user is able to save fullname, username, email, phonenumber and description under all that there is a button to save the information to the mLab database.
 
List Available Users (post-details) =>
Like in all the other pages the top is the marflix logo with the navigation buttons underneath. after you have a bar with the available users and underneath that bar there is a background image with all the available users loaded in from the database. Within that user element there are two buttons 
1.Edit
2.Delete
the delete button deletes the selected user from the database and the edit button brings you to the post-edit component

post-edit =>
 Consists of the Marflix logo followed by the pages navigation buttons and this page has a background image with the select users information ready to be edited under the information there is a button 
Update Post--
which updates the selected user in the database  

movies =>
Movies page consists the Marflix logo with the navigation buttons and all the Marvel movies Starting of with the oldest(first marvel movie) and ending on the most recent one the movies are displayed as buttons with images once you click on that image it brings you to the IMDB website of the movie. 

 