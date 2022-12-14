In this section, we will carry out the configuration plan our project will follow.

# 1. ISSUES MANAGEMENT

For the issues management we decided to divided the principal git issues into 2 tags:

* **General**: This tag will include future enhancements of the general overview of the project. For example, this configuration plan is in this category.

* **Iteration phase**: This tag will include all issues corresponding to the different basic phases of an iteration (requirements, analysis, design, implementation and testing).

*Our desired workflow would be as follows:* Once the planification of the project is finished, the project manager will open all the iteration issues, from the first to the last, assigning them to each working group. Following the CALENDAR, each group should finish his task and mark that issue as closed. This part is critical as this is the indicator for the next group to start working on his part. Deadlines must be met in order to finish the project on time. 

For the general issues, they will be opened sporadically and usually agreed in meetings. These are not critical unless it is explicitly specified.


# 2. BRANCHES DEFINITION

A total of 9 branches, 1 per iteration for implementation. As we will work in several iterations at the same time, and we will also have two modules for each iteration (client and server), we decided to work with each iteration in different branches.

* A total of 9 branches, 1 per iteration but for testing (example, it1-testing).

* 1 branch for the beta release.

* 1 branch for the alpha release.

* 1 branch for the documentation. To keep at a one place the visual paradigm files.

* Main development branch. Once an iteration gets ended, we will merge the iteration branch with the main branch, so we would be able to manage dependencies.

* Master branch (commercial version). Once a release gets ready, it would be merge with the master branch.

# 3. VERSIONING

Our versioning configuration will follow the common structure of "Major.minor.patch". At the beginning, our versions number will be 0.0.0 and when a stable version of the project is reached it will be 1.0.0. We will increment in 1 the minor unit for each iteration development as we are adding new functionalities compatible with previous version. So once an iteration is finished we will increase the minor unit and reset the patch to 0, according to the semantics versioning rules we are using.

Therefore, the versions of the system resulting per iteration are:

**1. Iteration 1:** (Login) v0.0.0 → v.0.1.0

In the iteration 1 we add the login functionality to the system, as a result, we increase the minor in 1 unit. Considering we can have erros in implementation, this could lead to the version of the system v.0.1.X, in which those X bug fixes would be performed in the branch “it1-testing”.

**2. Iteration 2:** (Business profile management) v0.1.0 → v.0.2.0

In the iteration 2 we add the business profile management to the system, as a result, we increase the minor in 1 unit. Considering we can have erros in implementation, this could lead to the version of the system v.0.2.X, in which those X bug fixes would be performed in the branch “it2-testing”.

**3. Iteration 3:** (Route Planning Management) v0.2.0 → v.0.3.0

In the iteration 3 we add the route planning management functionality to the system, as a result, we increase the minor in 1 unit. Considering we can have errors in implementation, this could lead to the version of the system v.0.3.X, in which those X bug fixes would be performed in the branch “it3-testing”.

**4. Iteration 4:** (Offers to pilgrims management) v0.3.0 → v.0.4.0

In the iteration 4 we add offers to pilgrim management functionality to the system, as a result, we increase the minor in 1 unit. Considering we can have errors in implementation, this could lead to the version of the system v.0.4.X, in which those X bug fixes would be performed in the branch “it4-testing”.

**5. Iteration 5:** (Current position information) v0.4.0 → v.0.5.0

In the iteration 5 we add the current position information functionality to the system, as a result, we increase the minor in 1 unit. Considering we can have errors in implementation, this could lead to the version of the system v.0.5.X, in which those X bug fixes would be performed in the branch “it5-testing”.

**6. Iteration 6:** (Business comment section management) v0.5.0 → v.0.6.0

In the iteration 6 we add business comment section management functionality to the system, as a result, we increase the minor in 1 unit. Considering we can have errors in implementation, this could lead to the version of the system v.0.6.X, in which those X bug fixes would be performed in the branch “it6-testing”.

**7. Iteration 7:** (Route blog administration) v0.6.0 → v.0.7.0

In the iteration 7 we add route blog administration functionality to the system, as a result, we increase the minor in 1 unit. Considering we can have errors in implementation, this could lead to the version of the system v.0.7.X, in which those X bug fixes would be performed in the branch “it7-testing”.

**8. Iteration 8:** (Pilgrims comment section management) v0.7.0 → v.0.8.0

In the iteration 8 we add pilgrims comment section management functionality to the system, as a result, we increase the minor in 1 unit. Considering we can have errors in implementation, this could lead to the version of the system v.0.8.X, in which those X bug fixes would be performed in the branch “it8-testing”.

**9. Iteration 9:** (Consult Statistics) v0.8.0 → v.0.9.0

In the iteration 9 we add the consult statistics functionality to the system, as a result, we increase the minor in 1 unit. Considering we can have errors in implementation, this could lead to the version of the system v.0.9.X, in which those X bug fixes would be performed in the branch “it9-testing”.

**8. Alpha release:** v.0.9.0 → v.1.0.0-alpha
The alpha release version should contain full functionality of the systems but may have some errors and bugs. If there will be a need to fix any error at that stage will provide versions v.1.0.0-alpha.X where X represents a number correlated to a bug fix.

**9. Beta release:** v.1.0.0-alpha → v.1.0.0-beta
The beta release version should contain the full functionality of the systems and be free of errors and bugs. Nevertheless, if a fix occurs versioning will be the same as in the alpha version.

**10. Final release v.1.0.0-beta → v.1.0.0** 


Visual paradigm files will follow the same rules described previously and will increment once a new diagram is implemented.

# 4. VPP FILES VERSIONING

Our versioning configuration will follow the common structure of "Major.minor.patch". But for these files we will make a **really important consideration**: 
* *Major* label will represent the iteration the diagrams belong to. 
* *Minor* label will only have 2 possible numbers, 1 if an Analysis diagram is added and 2 if a Design diagram is added. 
* *Patch* label will represent any possible fixed error among the diagrams.
* Also important to consider that the v0.0.0 is an exception of these versioning rules and will represent the [use case diagrams](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#3-use-case-diagrams). 

An example of this versioning rules:

* Analysis diagram of iteration 1: Pilgrimfy-v1.1.0

* Design diagram of iteration 8: Pilgrimfy-v8.2.0

* Fixed error in Design diagram of iteration 2: Pilgrimfy-v2.2.1

# 5. RELEASE PLAN
* The alpha version (v.1.0.0-alpha) will be released on 15th of December 2022. It will contain the full functionality of the systems but may have some errors and bugs.
* The beta version (v.1.0.0-beta) will be released on 19th of December 2022. It will contain the full functionality of the systems and be free of errors and bugs.
* The final version (v.1.0.0) will be released on 21st of December 2022. This version will be commercialized and made available for the users. This version will also contain public API.

