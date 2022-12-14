Iteration 5 corresponds to UC6 and FR6 "Current position information".

# 1. REQUIREMENTS
Done by Jakub and Gonzalo (28th November)

The pilgrim should be able to search for an specific point or resource according to his current position. However, for this UC we are only focusing on the server part. 

The server should be able to process information regarding to:
*  Calculate the current position  
*  Display resources based on that current position

# 2. ANALYSIS
Done by Jakub and Gonzalo (28th November)

For analysis part we made a Static Class Diagram of an Analysis Model:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT5Analysis.png)

# 3. DESIGN
Done by Lucía and Alejandro (28th November)

For design part we made a Static Class Diagram of a Design Model with the presentation, domain and persistence layers:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT5Design.png)

# 4. IMPLEMENTATION
Done by Gonzalo G (30th November)

We have decided to implement this classes in this iteration:
```
   
   * Server_Domain

    - Position v0.1.0
 
    - PositionController v0.1.0

       calculate_current_position() v.0.1.0

       display_resources() v.0.1.0

 
```
Problems detected:At the beginning we didn´t know exactly how to implement the version of the classes. We decided how to fix that following what we decided in Meeting #8.

Version 0.5.0

# 5. TESTING
Not Done