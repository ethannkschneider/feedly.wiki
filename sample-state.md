State Shape:   

    {  
      entities: {    
        rss_feeds: {    
          1:  {    
            id: 1,    
            url:  #,    
            name: #,    
            article_ids: [#, #, #, #, #, #]    
            }    
          ...    
          },   
        collections: {    
          1: {    
             id: 1,    
             name: #,    
             rss_feed_ids: [#, #, #...]    
             }  
          ...  
        },   
        articles: {  
          1: {  
            id: 1,   
            headline: #,   
            rss_feed_id: #,  
            author_name: #,  
            image_url: #,  
            date_published: #,  
            favorited: false,    
            read: false,  
            saved: true,        
            content: #    (note: some rss feeds are 'truncated' (only a blurb) -- why?)    
           }  
        ...  
         }    
       },    

       ui: {  
        loading: false/true  
      },    

      errors: {  
         login: ["incorrect username and password"]  
       },    

       session: {  
        id: #,   
        name: #,  
        email: #,  
        prof_pic_url: #  
       }  
    }  
