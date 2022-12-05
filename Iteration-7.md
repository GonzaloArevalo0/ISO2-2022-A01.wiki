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
Blog v0.7.0

BlogController v0.7.0
 *Function create_blog v0.7.0
 *Function delete_blog v0.7.0
 *Function add_photo v0.7.0
 *Function delete_photo v0.7.0
 *Function add_comment v0.7.0
 *Function modify_comment v0.7.0
 *Function delete_comment v0.7.0
 *Function add_pinterest v0.7.0
 *Function delete_pinterest v0.7.0
```
# 5. TESTING
Not done
