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
Package org.it9.Client_Domain:
 AdministratorControl v0.9.0
  *Function consult_numb_bussines v0.9.0
  *Function consult_numb_pilgrims v0.9.0
  *Function make_analysis_reviews v0.9.0
  *Function consult_numb_pilgrims_goodrates v0.9.0
Package org.it9.Presentation:
 JFrameAdministrator v0.9.0
Package org.it9.Server_Domain:
 Review_Analysis v0.9.0
  
```
# 5. TESTING
Not Done