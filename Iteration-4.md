Iteration 4 corresponds to UC4 and FR4 "Offers to pilgrims management".

# 1. REQUIREMENTS
Done by Jakub and Gonzalo (24th November)

The business owners to make an offer to the pilgrims (who have agreed to share specified data) to make them known and also to encourage the pilgrims to make another trip

The business owners must be able to:
* Make an offer to the most active pilgrims (who have agreed to share specified data)

The offer has to consist of:
* Discount
* Description

The server must have the functionality of:
* Calculating the activity of pilgrims
* Returning the most active pilgrims


# 2. ANALYSIS

Done by Jakub and Gonzalo (25th November)

For analysis part we made a Static Class Diagram of a Analysis Model:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT4Analysis.png)

# 3. DESIGN

Done by Lucía and Alejandro (28th November)

For design part we made a Static Class Diagram of a Design Model with the presentation, domain and persistence layers:


![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT4Design.png)
# 4. IMPLEMENTATION
Done by Gonzalo G (29th November)

We have decided to implement this classes in this iteration:
```

    * Client_Domain

     - BusinessOwnerControl v0.2.0
       
        makeOffer() v0.1.0 


    * Server_Domain

     - OfferForPilgrim v0.1.0
 
     - Offer_Controller v0.1.0

        calculatePilgrimActivity() v0.1.0

        getMostActivePilgrim() v0.1.0
     
     -BusinessOwner v0.3.0

       makeOffer() v0.1.0
    
     -BusinessOwner_Controller v0.2.0

       makeOffer() v0.1.0  
        
```
Problems detected: At the beginning we didn´t know exactly how to implement the version of the classes. We decided how to fix that following what we decided in Meeting #8. Also, we changed the image of the design diagram.

Version 0.4.0

# 5. TESTING
Not done