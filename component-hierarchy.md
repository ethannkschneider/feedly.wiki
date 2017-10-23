Component Hierarchy: 
* Root
    * App  
        * NavBar  
        * SideBar  
        * Main  
* Main  
    * Collection Index (w/ container)
        * Collection Index Item 
            * Article Index (w/ container; reusable)  
                * Article Index Items (full-article view will be toggled by click; reusable)  
* NavBar  
    * Session Buttons (w/ container)  
    * RSS SearchBar  
        * RSS Search Index (w/ container; this will also have a separate route once user hits 'enter') 
            * RSS Search Index Item
* SideBar  
    * Read Views Index (w/ container)  
        * Read Views Index Item  
    * Collection Views Index (w/ container)  
        * Collection Views Index Item  
    * Add Content Button