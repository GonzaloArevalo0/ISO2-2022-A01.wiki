Iteration 1 corresponds to UC1 and FR1. The system must be able to log users in, validate their credentials, and initialize the environment based on the user logged in since they have been characterized as "Login" operations.

# 1. REQUIREMENTS
Done by Jakub and Gonzalo (16th November)

We found that the two client systems and the server system were implied for the requirement phase. Depending on who is logging in, we identified two potential actors: the business owner and the application owner (we will called them "user" before they get logged).

The user must be able to:
* Register
* Login
* Validate its credentials


# 2. ANALYSIS
Done by Jakub and Gonzalo (18th November)

For analysis part we made a Static Class Diagram of a Analysis Model:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT1Analisys.PNG)

# 3. DESIGN
Done by Lucía and Alejandro (22nd November)

For design part we made a Static Class Diagram of a Design Model with the presentation, domain and persistence layers:

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/IT1Design.png)

# 4. IMPLEMENTATION
Done by Gonzalo Gómez (23rd November)

For implementing this parts we have decided to implement this classes:
```
  * Presentation:

   - JFrameLogin:v0.1.0
      
 * Client_Domain:

   - ClientControl: v0.1.0

      authenticate() v0.1.0

      register() v0.1.0        

 * Server_Domain:

   - Client: v0.1.0

   - Client_Controller: v0.1.0
   
      authenticate() v0.1.0

      register()  v0.1.0
 
   - BusinessOwner: v0.1.0

   - AppOwner: v0.1.0

  * Persistence:

   - DBAgent: v0.1.0
  ```

System Version:v0.1.0

Problems detected:At the beginning we didn´t know exactly how to implement the version of the classes. We decided how to fix that following what we decided in Meeting #8.

# 5 TESTING
Not done