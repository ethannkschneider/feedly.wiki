Schema:  

* users:  
    * id  
    * name  
    * email  
    * password_digest  
    * session_token  
    * timestamps

* rss_feeds:   
    * id  
    * name  
    * url  
    * timestamps

* collections:  
    * id  
    * name  
    * user_id  
    * timestamps 

* subscriptions:  
    * id  
    * rss_feed_id  
    * collection_id  
    * timestamps 

note: The subscriptions join table has foreign keys for the rss feed and the collection it belongs to. Since each collection belongs to one user (see collections table), we have the following has-many-through association between users and rss feeds: users => collections => subscriptions => rss_feeds.

* articles:  
    * id  
    * rss_xml_data (?)  
    * rss_feed_id  
    * timestamps  

note: I can think of two plausible ways of storing articles on the backend:  
(1) By first parsing the rss feed they came from on the front end, and then storing all appropriate content and metadata on the backend in specific columns in the articles table (e.g. 'headline', 'author', 'date published', etc.).  
(2) By simply extracting the raw xml data from the rss feed pertaining to the article, and storing the raw xml data on the backend. The data could then be parsed (using jbuilder?) before being sent back to the front end when needed.  
 
note: Articles are saved to the database only when they are marked "read" or "saved" by a user. The following two join tables connect users to relevant sets of articles.  


* article_savings:  
    * article_id  
    * user_id  
    * timestamps

* article_reads:  
    * article_id  
    * user_id  
    * timestamps  

(bonus)
*Search: One way to implement a search would be to manually look for rss feeds for popular content-generating sites, store their information in the rss_feeds table, and then have the frontend search feature simply look through all rss feeds matching either a name or a tagging (hence the tags and taggings tables below). These seems doable, but having to manually add rss feeds to the database seems inefficient. Is there a better way? 

* tags:  
    * id  
    * tag_name  
    * timestamps  

* taggings:  
    * id  
    * tag_id  
    * rss_feed_id  
    * timestamps
