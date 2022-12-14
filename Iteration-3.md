Iteration 3 corresponds to UC5 and FR5 "Route Planning Management".

# 1. REQUIREMENTS
Done by Jakub and Gonzalo (23th November)

The pilgrim should be able to plan their own routes. However, for this UC we are only focusing on the server part. 

The server should be able to process information regarding to:
* Add new routes
* Edit and delete information about these routes
* Display details about their routes

When adding a new route it should have the following characteristics for the server to process it:
*  Name of the route  
*  Begin date and end date
*  List of resources willing to visit
*  Additional description or comment

# 2. ANALYSIS
Done by Jakub and Gonzalo (23th November)

For analysis part we made a Static Class Diagram of a Analysis Model:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT3Analysis.PNG)

# 3. DESIGN
Done by Lucía and Alejandro (25th November)

For design part we made a Static Class Diagram of a Design Model with the presentation, domain and persistence layers:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT3Design.png)
# 4. IMPLEMENTATION
Done by Gonzalo G (28th November)

We have decided to implement this classes in this iteration:
```
   * Presentation:

      - JFrameLogin:v0.2.0
     
      - JFrameBusinessOwner:v0.2.0
   
   * Server_Domain:
     
      -Resources v0.1.0
    
        getName() v0.1.0

        setName() v0.1.0

        getType() v0.1.0

        setType() v0.1.0

        getLocation() v0.1.0

        setLocation() v0.1.0

        Resources() v0.1.0
          
      -Route v0.1.0 
       
        getName() v0.1.0

        setName() v0.1.0

        getBegin_date() v0.1.0

        setBegin_date() v0.1.0

        getEnd_date() v0.1.0

        setEnd_date() v0.1.0

        getDescription() v0.1.0

        setDescription() v0.1.0

        Route() v0.1.0

      -Route_Controller v0.1.0

        add_route() v0.1.0

        modify_route() v0.1.0

        display_route v0.1.0

      -Client v0.2.0
 
        getLogin() v0.1.0

        setLogin() v0.1.0

        getPassword() v0.1.0

        Client() v0.1.0

        setPassword() v0.1.0

      -BusinessOwner v0.2.0
       
        getBusiness_name() v0.1.0

        setBusiness_name() v0.1.0

        getType() v0.1.0

        setType() v0.1.0
       
        BusinessOwner() v0.1.0

      -AppOwner v0.2.0
     
        getName() v0.1.0

        setName() v0.1.0

        getDni() v0.1.0

        setDni() v0.1.0

        getAddress() v0.1.0

        setAddress() v0.1.0

        AppOwner() v0.1.0


     
 


```
Problems detected:At the beginning we didn´t know exactly how to implement the version of the classes. We decided how to fix that following what we decided in Meeting #8.Also we changed the image of the design diagram.

Version 0.3.0

# 5. TESTING

Not Done