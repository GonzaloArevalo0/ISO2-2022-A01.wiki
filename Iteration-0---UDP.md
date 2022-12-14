# 1. TEAM GROUPS 

We decided to divide our team in 3 couples. We will try to share all roles depending on the iteration in order to get everyone to experience every role. 
One person of the couple will upload and update the designated part and will correspond as work done for the couple (changed in meeting 3 with the departure of Furkan) The couples are:
* Gonzalo Gómez
* Lucía de Ancos and Alejandro Sánchez
* Gonzalo Arévalo and Jakub Konieczny

In order to organize our project we decided to assing the following to the different roles:
* _Secretary_: In charge of documentation.
* _Project manager_: In charge of taking the decisions in the project in case of doubt.

# 2. FUNCTIONAL REQUIREMENTS

We discussed about the statement of the project and we concluded that the functional requirements for each type of user of Pilgrimfy (pilgrims, business owners, owners of Pilgrimfy) will be: (decided in _Meeting1_)

All users:
* FR1. Login

Business owners:
* FR2. Business profile management
* FR3. Business comment section management
* FR4. Offers to pilgrims management 

Pilgrims:
* FR5. Route planning management 
* FR6. Current position information
* FR7. Route blog administration 
* FR8. Pilgrims comment section management

Application owners:
* FR9. Consult statistics



**2.1. FUNCTIONAL REQUIREMENTS EXPLANATION:**

For a better understanding of the functional requirements presented, we decided to explain what function every FR is including.

`FR1` as it name says, a login will be implemented to establish the different type of users described before. Credentials will be needed to access the platform.

`FR2` allows the business owners to add, edit, delete, display every detail about their business

`FR3` let the owners read and answer to pilgrims comments


`FR4` gives the possibility to business owners to make an offer to the pilgrims (who have agreed to share specified data) in order to make them be known and also to encourage the pilgrims to make another trip.

`FR5` pilgrims are offered the option to plan the stages indicating them the available resources at that time and they can also look for information about other paths in order to make sure they choose the best option for their trip. 


`FR6` englobes the searching of different resources at any point of the route and the display of all the stages the pilgrim planned.

 `FR7` will represent the action of creating a blog, from the pilgrim side, based on his experience along the route (photos, reviews of resources...).

`FR8` seeks to pilgrims can comment the different businesses included in the application. 

`FR9` includes that managers of the application can check some statistics such as the number of business, number of pilgrims users, number of pilgrims reviews and marks and analysis of pilgrims route in order to recommend a new one.


To continue, we map the Functional Requirements to the Use Cases (UCs) and prioritize UC considering the criteria of giving more priority to the basic management of the information and less to the complementary services. Finally, we map UCs to iterations, considering the milestones of each stage


| FR# | UC | PRIORITY | ITERATION | DEFINITION |
| :---: | :---: | :---: | :---: | :---: |
| FR1 | UC1 | 1 | It1 | Login |
| FR2 | UC2 | 2 | It2 | Business profile management  |
| FR5 | UC5 | 2 | It3 | Route Planning Management |
| FR4 | UC4 | 3 | It4 | Offers to pilgrims management |
| FR6 | UC6 | 3 | It5 | Current position information |
| FR3 | UC3 | 4 | It6 | Business comment section management |
| FR7 | UC7 | 4 | It7 | Route blog administration |
| FR8 | UC8 | 4 | It8 | Pilgrims comment section management |
| FR9 | UC9 | 5 | It9 | Consult Statistics |


In addition, we have mapped the UCs to iteration, and determined which of those iterations belong to each cycle of UDP. The It0 has been realized in  the inception phase where we defined the life cycle goals. In the elaboration phase, we determined the system architecture baseline, here we have included It1, It2, It3, It5. In the construction phase, we included the iterations that corresponds to the initial working capability: It4,It6,It7,It8,It9. And in transition phase, we included one last iteration for product delivery It10.  

| INCEPTION | ELABORATION | CONSTRUCTION | TRANSITION |
| --- | --- | --- | --- |
| It0 | It1, It2, It3, It5 | It4, It6, It7, It8, It9 | It10 |


# 3. USE CASE DIAGRAMS

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/UCBusinessOwner.PNG)
![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/UCPilgrim.PNG)
![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/UCAppOwner.PNG)
![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/UCServerApp.PNG)

# 4. IMPORTANT CONSIDERATIONS
Capturing the functional requirements of the project statement, we realized we could give the project a client-server point of view. The client parts, by its nature, will require less time. However, the server part will take us more time as all processing and operations of the data are managed here. As described in the functional requirements, we will consider as 1 an use case including client and server point of view. For example, for the login part in iteration 1, we are going to develop it for the business owner client, application owner and server point of view as a whole.

After consultation about state of the work, we were allowed to continue project with a part of our described applications. We decided to  omit Pilgrim_client for the rest of the project in order to have more time to focus on the most important part and improve quality of work. 

# 5. TIME ESTIMATION
In order to calculate the estimated time for each of the disciplines we have based ourselves on the estimated effort in hours between the client and the server. This time estimation is justified by other project experiences.  The time of the disciplines corresponds to the effort made by the couple as we have worked in this way. We also take into account the use of the springs made.
<!---
*PILGRIMS*
| REC | UC | DEFINITION | PRIORITY | REQS | ANALYSIS | DESING | IMPLEMENTATION | TESTING |
| :--: | :--: | -- | :--:| :--: | :--: | :--: | :--: | :--: |
| FR1 | UC1 | Login | 1 | 2 | 2 | 3 | 3 | 1 |
| FR5 | UC5 | Route Planning Management | 2 | 4 | 4 | 6 | 7 | 1 |
| FR6 | UC6 | Current position information | 2 | 2 | 5 | 8 | 3 | 1 |
| FR7 | UC7 | Route blog administration | 4 | 3 | 5 | 4 | 2 | 2 |
| FR8 | UC8 | Pilgrims comment section management | 4 | 3 | 2 | 4 | 2 | 1 |
-->
*BUSINESS OWNER*
| REC | UC | DEFINITION | PRIORITY | REQS | ANALYSIS | DESING | IMPLEMENTATION | TESTING
| :--: | :--: | -- | :--: | :--: | :--: | :--: | :--: | :--: |
| FR1 | UC1 | Login | 1 | 2 | 3 | 2 | 2 | 1 | 
| FR2 | UC2 | Business profile management  | 2 | 3 | 2 | 4 | 1 | 1 | 
| FR3 | UC3 | Business comment section management  | 4 | 1 | 7 | 6 | 6 | 1 | 
| FR4 | UC4 | Offers to pilgrims management  | 3 | 3 | 3 | 6 | 7 | 1 | 

*APPLICATION OWNER*
| REC | UC | DEFINITION | PRIORITY | REQS | ANALYSIS | DESING | IMPLEMENTATION | TESTING |
| :--: | :--: | -- | :--:| :--: | :--: | :--: | :--: | :--: |
| FR1 | UC1 | Login | 1 | 2 | 2 | 3 | 3 | 1 |
| FR9 | UC9 | Consult Statistics | 5 | 3 | 6 | 3 | 4 | 1 | 

*SERVER APPLICATION*
| REC | UC | DEFINITION | PRIORITY | REQS | ANALYSIS | DESING | IMPLEMENTATION | TESTING | 
| :--: | :--: | :--: | :--:| :--: | :--: | :--: | :--: | :--: | 
| FR1 | UC1 | Login | 1 | 1 | 3 | 4 | 2 | 1 | 
| FR2 | UC2 | Business profile management | 2 | 2 | 6 | 9 | 7 | 1 |  
| FR3 | UC3 | Business comment section management | 4 | 3 | 1 | 5 | 3 | 1 |   
| FR4 | UC4 | Offers to pilgrims management | 3 | 4 | 5 | 4 | 2 | 1 |  
| FR5 | UC5 | Route Planning Management | 2 | 2 | 3 | 5 | 3 | 2 |  
| FR6 | UC6 | Current position information | 3 | 4 | 3 | 4 | 5 | 2 | 
| FR7 | UC7 | Route blog administration | 4 | 4 | 3 | 5 | 6 | 1 | 
| FR8 | UC8 | Pilgrims comment section management | 4 | 2 | 6 | 3 | 4 | 2 | 
| FR9 | UC9 | Consult Statistics | 5 | 3 | 1 | 7 | 3 | 1 | 

*FUNCTIONAL GROUPING*

For functional grouping we grouped corresponding use cases from server application and  owner or business owner applications.

| REC | UC | DEFINITION | PRIORITY | REQS | ANALYSIS | DESING | IMPLEMENTATION | TESTING | 
| :--: | :--: | :--: | :--:| :--: | :--: | :--: | :--: | :--: | 
| FR1 | UC1 | Login | 1 | 5 | 8 | 9 | 7 | 3 | 
| FR2 | UC2 | Business profile management | 2 | 5 | 8 | 13 | 8 | 2 |  
| FR3 | UC3 | Business comment section management | 4 | 4 | 8 | 11 | 9 | 2 |    
| FR4 | UC4 | Offers to pilgrims management | 3 | 7 | 8 | 10 | 9 | 2 |  
| FR5 | UC5 | Route Planning Management | 2 | 2 | 3 | 5 | 3 | 2 |  
| FR6 | UC6 | Current position information | 3 | 4 | 3 | 4 | 5 | 2 | 
| FR7 | UC7 | Route blog administration | 4 | 4 | 3 | 5 | 6 | 1 | 
| FR8 | UC8 | Pilgrims comment section management | 4 | 2 | 6 | 3 | 4 | 2 | 
| FR9 | UC9 | Consult Statistics | 5 | 6 | 7 | 10 | 7 | 2 | 

Total number of time need to finish iterations is estimated for 239 hours. In order to reduce overall time and cost we decided to work in parallel. We split our team into 3 groups.


# 6. PLANNING CALENDAR

![](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/wikiPhotos/planning_schedule.png)
[Download link](https://github.com/GonzaloArevalo0/ISO2-2022-A01/blob/documentation/planning_schedule.xlsx) for a better quality.


We estimate that we end iterations until 9th of December. Moreover, as stated in configuration management, we planed to make alpha release on 15th of December, beta release on 19th of December and a final release on 21st of December. 

# 7. BUDGET

Each working hour of each member of a team costs 20€. The cost of Interanion 0 is 1000€, and the cost of the last Interaction is estimated at 2000€. We also assume that we will no have any other additional expenses. The final cost of a project is estimated at 26900€ (239h * 5people * 20€  + 1000€ + 2000€ ).

