To start the Web server and android App, follow the README page.

Navigate To localhost:X/ In Your Web Broweser After You Run The Docker Compose

Click on register:

![411313166-cf348963-8728-4682-a254-f0b3ee43d30b](https://github.com/user-attachments/assets/282876a2-4969-434f-821a-289e14ebd374)

Register A New User In The Web Server:

Fill the needed fields: ( two things : 1. put @gmail.com in the gmail field 2. the password should be at least 8 character long)

![2_register](https://github.com/user-attachments/assets/eb054c36-cc13-402c-946c-3cf916022d85)

After you enter the home page, you need to open MongoDB and switch the user you logined as to Admin:

Change isAdmin field to true:

![image](https://github.com/user-attachments/assets/19510e7a-3ff1-4db4-b4f1-55851ab51290)

Refresh your page. And than click on Admin in the top menu:

![image](https://github.com/user-attachments/assets/a93f44a2-c55e-445c-9946-0c36343391ae)

Put the name and the description of the new category, and click Add category:

![3_admin_add_category](https://github.com/user-attachments/assets/dc897e74-5c38-46af-baa7-1fa4277fc6b5)

Put all the fields to create a movie, and choose a thumbnail and video by clicking on Browse, this will open your file Explorer:

You will be needed to choose first a image, and than a video.

![image](https://github.com/user-attachments/assets/e4a8e43e-fb4e-47c7-9fbc-e6fc0bfa817b)

Click on Add Movie:

Put in notice to write a numeric length , in minutes ( This also aplies to the android app)

![4_admin_add_movie](https://github.com/user-attachments/assets/36c64b08-5f11-493f-92dd-f9c069535921)

If you want to edit a movie, you will need first to get its id from MongoDB, and than search the movie.

After you click on Search, if the movie id was correct, this will open up:

![5_admin_edit_movie](https://github.com/user-attachments/assets/21de4974-03c4-403d-9b2a-d54b5b1e2ab6)

Returning to the homepage, you will see a top movie that is automaticly played:

You are able to click on Play, and the movie will open up the description page.

![6_homepage_for_admin](https://github.com/user-attachments/assets/dd3bd9ef-56c8-4201-99cf-68172d6d5a3f)

You can also scroll down and choose a movie to watch:

![7_home_with_movies](https://github.com/user-attachments/assets/b75e2fd4-1530-4bdc-8064-0ccf36b9cc06)

hovering with the mouse on a movie will show a More Info button that will take you to the movie description page:

![image](https://github.com/user-attachments/assets/ccb87daf-d346-4019-8e42-d2090b43da98)

This is the description page:

![10_watching_movie](https://github.com/user-attachments/assets/51998d6a-742c-450d-a430-373aae9b1a29)

Clicking on Play will move you to the video player:

![image](https://github.com/user-attachments/assets/12a45733-e135-45ea-bd4e-a71207482def)

And, you can search movies by categories using the top menu button Watch By Categories:

![8_showing_category](https://github.com/user-attachments/assets/a47c13a3-48ef-41e3-b4c5-6093a7c3ced2)

You can also change the theme of the application using the Dark/Light button in the top menu:

![9_light_mode](https://github.com/user-attachments/assets/df2e08ba-1e36-471d-915f-7b8c1ddc8b84)

If you click on the search icon you will enter a search page:

Here you can enter your query and movies that contain the query will show up

clicking on a movie will enter you to the description page

![11_search](https://github.com/user-attachments/assets/17209725-cd2c-4c7a-b24d-f3be6350d4bf)

And in dark theme:

![12_search_dark](https://github.com/user-attachments/assets/95d57ed4-4e7f-4388-8376-40782b9eb580)

Login in from a different user:

![13_login](https://github.com/user-attachments/assets/e555ab9b-db80-4926-bb0b-32b550327a8f)

The user is not admin, so there is not Admin button in the top menu:

![14_not_admin](https://github.com/user-attachments/assets/d4d34806-6dc4-44c9-885f-fab91e22be77)

If we enter a movie description page, we will be able to see the recommendations :

![15_getting_recommendations](https://github.com/user-attachments/assets/5fa2c8cb-1af1-4468-a042-5b19c3d49ff4)


Now showing the android app flow:

Login in as the admin user:

![image](https://github.com/user-attachments/assets/6439ce39-ef0c-4f61-ab00-33ff2da2ff0f)

(put in notice i changed the movies from the web)

The home page will open up:

![image](https://github.com/user-attachments/assets/5b9d8e03-1eab-4be8-a27a-2015bb3bc2a5)

If you click on the top left menu button , a menu will open up:

![image](https://github.com/user-attachments/assets/8a8fae52-378f-4d2c-af4f-e3fa5492ef90)

Opening the admin page:

![image](https://github.com/user-attachments/assets/ee56f43c-8ba5-4634-b76e-ae48130f8cc2)

After clicking on Add Movie, you will need to put in the details , and to choose a thumbnail and video from your gallery 
If you are running a emulator, you will not be able to create a movie in the android app.

![image](https://github.com/user-attachments/assets/a6264491-286a-46a3-afcc-0809905861fa)

Clickin on add category and puting the required fields, will update the list of categories:

![image](https://github.com/user-attachments/assets/478ecb8e-1119-4c9e-b8f2-d243b4064b85)

You will also be able to search for a movie using movie id from MongoDB

Put the id on the bottom search tool:

If the id is correct, this will show up:

![image](https://github.com/user-attachments/assets/281e3257-c5ed-4559-ad6d-42d49551fc80)

You can also change the theme of the application using the Toggle theme button in the side menu

![image](https://github.com/user-attachments/assets/fdb5fb9f-0aaf-4467-9ec7-2667fa6b055e)

You can also search for movies by categgoies:

Put in notice : Only categories with at least one valid movie will show up

![image](https://github.com/user-attachments/assets/bdf620ad-faea-47ed-a381-9ca5ddc8c9cc)

If you click on Play button in the top movie, the movie description page will open up:

The same will happen if you click on a movie from the bottom lists.

![image](https://github.com/user-attachments/assets/ffca31ea-a4bb-4664-9c8a-a14d2df73241)

If you click on watch now, the movie will be played:

![image](https://github.com/user-attachments/assets/0dbd23cf-7141-4ed7-a33b-044528a2e83b)


Clicking on the search icon on the top right, will open up the search activity:

![image](https://github.com/user-attachments/assets/3b174416-375b-4f87-91fe-db2b5a640d67)

Clicking on the movie that pop ups will move you to the movie description activity, and from there you will be able to watch the movie by clicking Watch Now.

Now, lets register with a different user:

Click on log out in the side menu, and than click on Get Started:

Fill the required fields ( two things : 1. put @gmail.com in the gmail field 2. the password should be at least 8 character long)

![image](https://github.com/user-attachments/assets/48847aeb-95b8-4c18-ae36-0baf18e60cc7)

Dont forget to relode the page by scrolling up.

![image](https://github.com/user-attachments/assets/fccd0f65-e7a8-4265-81b7-bd69d5c46200)

Now we watch the movie that the new user wants to watch with the old user

![image](https://github.com/user-attachments/assets/208c530f-4eb8-43c0-8b96-647ee27b5eb3)

And some more movies...

Now we see the recommendation system at work, when in the move description activity , click on Find Similar Movies:


