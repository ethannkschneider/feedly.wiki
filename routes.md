Frontend Routes: 

* /login  
* /signup  
* /my       (note: basically a category index view page)  
* /category/:category_id  (note: category show page, containing article index)  
* /latest     (note: basically an article index page)  
* /entry/:article_id    (note: basically an article show page)  
* /saved  
* /subscription/:feed_id  (note: basically an rss_feed show page)  
* /account  
* /account/general  
* /account/profile  
* /discover/sources/search  


Backend Routes (API Endpoints): 

(note: These are very rough...my general approach may need to be overhauled.)

session:  
* POST api/session (note: login)  
* DELETE api/session (note: logout)

users: 
* POST /api/users --- (note: sign up) 
* (POTENTIALLY: ) GET /api/users/:user_id --- (note: Fetch current user's info, including associated collections, followed feeds, and saved articles. These will be stored in separate, normalized tables. We'll have other backend routes for fetching more specific data (e.g. saved articles only), but it seems reasonable to me to fetch a big batch of user data upon login?

articles: 
* POST /api/articles --- adds newly saved or read article to the database; adds new 'saving' or 'read' join table entry  
* PATCH /api/articles/:id --- updates related entries in reads / savings tables (e.g. mark aa unread an article that was previously marked as read) 

collections:  
* GET /api/collections --- gets all collections, associated feeds, and saved articles associated with the user
* POST /api/collections --- adds new collection 
* DELETE /api/collections/:id --- deletes collection
* PATCH /api/collections/:id --- update collection, e.g. add or subtract rss_feeds (and updated related tables), change name, etc.) ==> NOTE: Should this instead be handled by the join table?

rss_feeds: 
* POST /api/rss_feeds --- add a new RSS feed to the database 


   



