Frontend Routes: 

/login  
/signup  (note: on real site, there is a '/welcome' route with a modal displaying either sign up or login form)  
/my       (note: basically a category index view page)  
/category/:category_id  (note: category show page, containing article index)
/latest     (note: basically an article index page)
/entry/:article_id    (note: basically an article show page)  
/saved  
/subscription/:feed_id  (note: basically an rss_feed show page)  
/account  
/account/general  
/account/profile  
/discover/sources/search  


Backend Routes (API Endpoints): 

session:  
- POST /session (note: login)  
- DELETE /session (note: logout)

users: 
-GET /api/users/:user_id --- (note: Fetch current user's info, including associated collections, followed feeds, and saved articles. These will be stored in separate, normalized tables. We'll have other backend routes for fetching more specific data (e.g. saved articles only), but it seems reasonable to me to fetch a big batch of user data upon login.   
-POST /api/users --- (note: sign up)    
--PATCH /api/users/:user_id --- (note: This could be used to update instances of a user's saved articles or followed publications, a la the way Ali used PATCH in lecture. 


publications: 
-GET /api/index -- maybe useful for searching?

collections_publication_join_table: (this is also a big question mark)
-POST /api/subscription -- for adding a publication to a category (?)
-DELETE /api/subscription/:sub_id ---for removing a publication from a category (?)