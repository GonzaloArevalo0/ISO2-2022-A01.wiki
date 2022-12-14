Iteration 2 corresponds to UC2 and FR2 "Business profile management".

# 1. REQUIREMENTS
Done by Jakub and Gonzalo (21th November)

The business owner is a user that wants to offer services for pilgrims. 

The business owners must be able to:
* Add their businesses
* Edit and delete information about them
* Display details about their business

To add new offing for pilgrims business owner will need to provide an information about:
*  Name of a business 
*  Type of a business (hotel, restaurant, …)
*  Address 
*  Description

# 2. ANALYSIS
Done by Jakub and Gonzalo (22th November)

For analysis part we made a Static Class Diagram of a Analysis Model:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT2Analisys.png)

# 3. DESIGN
Done by Lucía and Alejandro (24nd November)

For design part we made a Static Class Diagram of a Design Model with the presentation, domain and persistence layers:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT2%20Desing.png)

# 4. IMPLEMENTATION
Done by Gonzalo G (25th November)
We have decided to implement this classes in this iteration:
```
  * Presentation:

   - JFrameBusinessOwner v0.1.0

  * Client_Domain:

   - BusinessOwnerControl v0.1.0

      addBusiness() v0.1.0

      editInfo() v0.1.0

      deleteInfo() v0.1.0
 
      displayBusinessDetails() v0.1.0

   * Server_Domain: 

    - BusinessOwnerControler v0.1.0

       addBusiness() v0.1.0

       editInfo() v0.1.0

       deleteInfo() v0.1.0

       displayBusinessDetails() v0.1.0

    - OfferedService v0.1.0
```
We added the class OfferedService v0.2.0 fixed in meeting #5 on 28th November   

Problems detected: At the beginning we didn´t know exactly how to implement the version of the classes. We decided how to fix that following what we decided in Meeting #8.

Version 0.2.0
 

# 5. TESTING
Not Done