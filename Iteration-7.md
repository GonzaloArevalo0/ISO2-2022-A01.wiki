Iteration 7 corresponds to UC7 and FR7 "Route blog administration".

# 1. REQUIREMENTS
Done by Jakub and Gonzalo (30th November)

The pilgrim should be able to publish a blog of the route sharing photos, comments and point of interest. However, for this UC we are only focusing on the server part. 

The server should be able to process information regarding to:
* Creating or deleting a new blog
* Adding or deleting shared photos
* Adding, editing or deleting comments
* Adding or deleting point of interest

When adding a new blog it should have the following characteristics for the server to process it:
* Date of creation 
* Route associated to the blog

# 2. ANALYSIS
Done by Jakub and Gonzalo (30th November)

For analysis part we made a Static Class Diagram of an Analysis Model:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT7Analysis.png)

# 3. DESIGN
Done by Lucía and Alejandro (1st December)

For design part we made a Static Class Diagram of a Design Model with the presentation, domain and persistence layers:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT7Design.png)

# 4. IMPLEMENTATION
Done by Gonzalo G (5th December)

We have decided to implement this classes in this iteration:
```
   * Server_Domain:

      -Blog v0.1.0 
        
        getDate_creation() v0.1.0

        setDate_creation() v0.1.0

      -BlogController v0.1.0

        create_blog() v0.1.0

        delete_blog() v0.1.0

        add_photo() v0.1.0

        delete_photo() v0.1.0

        add_comment() v0.1.0

        modify_comment() v0.1.0

        delete_comment() v0.1.0

        add_pinterest() v0.1.0

        delete_pinterest() v0.1.0


```
Problems detected:At the beginning we didn´t know exactly how to implement the version of the classes. We decided how to fix that following what we decided in Meeting #8.

Version 0.7.0
# 5. TESTING
Not done
