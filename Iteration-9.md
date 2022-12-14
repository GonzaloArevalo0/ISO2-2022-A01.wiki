Iteration 9 corresponds to UC9 and FR9 "Consult Statistics".

# 1. REQUIREMENTS
Done by Jakub and Gonzalo (2nd December)

The administrator should be able to consult statistics about the application. 

The administrator must be able to:
* Consult number of businesses added to Pilgrimfy
* Consult number of pilgrims that are using or used the application
* Consult number of pilgrims who rated 4 or 5 stars the different services
* Making an analysis of the most important reviews


# 2. ANALYSIS
Done by Jakub and Gonzalo (5th December)

For analysis part we made a Static Class Diagram of an Analysis Model:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT9Analysis.png)

# 3. DESIGN
Done by Lucía and Alejandro (5th December)

For design part we made a Static Class Diagram of a Design Model with the presentation, domain and persistence layers:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT9Design.png)

# 4. IMPLEMENTATION
Done by Gonzalo G (9th December)

We have decided to implement this classes in this iteration:

```
   * Presentation

    - JFrameAdministrator v0.1.0 

   * Client_Domain

    - BusinessOwnerControl v0.3.0
     
       seeComments() v0.1.0

       respondComments() v0.1.0    

    - AdministratorControl v0.1.0

       consult_numb_business() v0.1.0

       consult_numb_pilgrims() v0.1.0

       make_analysis_reviews() v0.1.0

       consult_numb_pilgrims_goodrates() v0.1.0


   * Server_Domain 

      - AppOwnerControler v0.1.0

        control_numb_business() v0.1.0

        consult_numb_pilgrims() v0.1.0

        make_analysis_reviews() v0.1.0

        consult_numb_pilgrims_goodrates() v0.1.0

      - Review_Analysis v0.1.0

    
  
```
Problems detected:At the beginning we didn´t know exactly how to implement the version of the classes. We decided how to fix that following what we decided in Meeting #8.

Version 0.9.0

# 5. TESTING
Not Done