# MEETING #1 (18/10/2022)

An hour and a half of meeting in order to make sure everyone understands the project, the organization of the team groups and a draft of the functional requirements we caught from the project.

**PLANNING FOR THIS MEETING:**
```
1. Roles election and team groups creating
2. Meetings schedule
3. First touch with the project statement
4. Functional requirements
```
_1. ROLES ELECTION AND TEAM GROUPS CREATION_

We all decided to assign each role to each person as explained in [roles](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#1-team-groups).

_2. MEETING SCHEDULE_

We decided to meet every Monday as predetermined day and the time will be set in the meeting before, in order to fit everyone's schedule.

 _3. FIRST TOUCH WITH THE PROJECT STATEMENT_

We all together read the project statement uploaded and made sure everyone understands what the project consists of.

_4. FUNCTIONAL REQUIREMENTS_

We discussed about all the functions described in the statement and transformed them into functional requirements. We also explained on what did we based our decisions to make the [functional requirements](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#2-functional-requirements).


# MEETING #2 (09/11/2022)

A 2 hours meeting to organize the planning of the future work and developing the use case diagram.

**PLANNING FOR THIS MEETING:**

```
1. Planning of the project
 1.1 Iterations priorities
 1.2 Time estimation
 1.3 Use case diagram
 1.4 Project budget
```
_1.1 ITERATION PRIORITIES_

We established the priority of each iteration according to a criteria explained in [priorities](Iteration-0---UDP#2-functional-requirements).

_1.2 TIME ESTIMATION_

We made a [time estimation](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#4-time-estimation) of the development of the project organizing it as a calendar. With this estimation we have a better overview of the project and every member can check it as a guideline of their work to do.

_1.3 USE CASE DIAGRAM_

As the statement said, we mapped functional requirements and use cases as 1:1. We also developed the [use case diagram](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#3-use-case-diagrams) from a client-server point of view.

_1.4 PROJECT BUDGET_

We agreed a budget for the project. In this case the boss will pay us 20€ independently of our role, a pretty controversial decision. This calculation is better explained in [budget](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#7-budget)

# MEETING #3 (16/11/2022)

A 2 hours meeting to keep on with the planning and make some considerations about the applications we are going to develop. Also Furkan parted ways with us. This is one of the most important meeting so far because we made decisions that will significantly affect the overall project.

**PLANNING FOR THIS MEETING:**

```
1. Calendar of the planning
2. Application considerations
3. Quality
4. Configuration plan
5. A member left the project
```
_1. CALENDAR OF THE PLANNING_

We decided to create a calendar according to the time estimation developed last meeting. This [calendar](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#6-planning-calendar) will fit the amount of hours calculated from the time estimation of the applications to be developed, with the 40 workable hours in a week (agreed in the contract with human resources).

So from now, we will create all the issues corresponding to all different tasks of the iterations assigned. We will have a tag to indicate whether the issue corresponds to an iteration or to a general project issue. This will be explained in [configuration plan](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Configuration-plan).

_2. APPLICATION CONSIDERATIONS_ 

This is one of the most important considerations of the project. As a team decision, agreed with the boss, we are going to develop only 3 out of 4 applications described in [functional requirements](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#2-functional-requirements) and [use case diagrams](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#3-use-case-diagrams). We decided to discard Pilgrim_client and focus on the rest. This decision is better explained in [important considerations](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#4-important-considerations).

_3. QUALITY_

We decided which quality characteristics we will try to fit in our project. This part is better developed in [quality characteristics](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Quality-Characteristics).

_4. CONFIGURATION PLAN

For the configuration plan of our project we decided in this meeting how the [versioning](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Configuration-plan#3-versioning) is going to be and also how are we going to organize the [git branches](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Configuration-plan#2-branches-definition). Also how are the [issues](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Configuration-plan#1-issues-management) going to be managed for a better track of the project workflow.

_5. A MEMBER LEFT THE PROJECT_

Sadly, we had to part ways with Furkan as he decided to leave the project. For this reason we re-created the [working groups](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#1-team-groups) and adapted them to the amount of work to be done in the future.

# MEETING #4 (22/11/2022)

A 45 minutes meeting to control everyone is going well with their role in each iteration. Also a really important doubt was raised about the versioning of Visual Paradigm files.

**PLANNING FOR THIS MEETING:**

```
1. Control of the work done
2. Visual Paradigm files versioning
```
_1. CONTROL OF THE WORK DONE_

Everyone explained in a brief way their work so far. Any incident or error was reported but a doubt about Visual Paradigm was raised and solved. This decision is better explained in the next section.

_2. VISUAL PARADIGM FILES VERSIONING_

As we are trying to represent the analysis and design phases with UML diagrams, we were just uploading an image of it in the corresponding part of each iteration. However, we decided to document it in a better way by uploading the Visual Paradigm files in the documentation branch so versioning rules are necesary. This VPP files versiong is developed in [Visual Paradigm files versioning](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Configuration-plan#4-vpp-files-versioning).

# MEETING #5 (28/11/2022)

An hour meeting to control everyone is going well with their role in each iteration. We also talked about the possibility to pull the first iterations.

**PLANNING FOR THIS MEETING:**

```
1. Control of the work done
2. Pull requests
```
_1. CONTROL OF THE WORK DONE_

Everyone explained in a brief way their work so far. We detected an error in iteration 2: a class was missing in the Design diagram. We fixed the problem in v2.2.1 of the VPP files and merged it in stable version v4.2.0. This also affected the implementation part, so the corresponding missing class was added. 

We also realized a misunderstanding in the branching part. We added in IT2 all files corresponding to the previous iterations. This was a mistake and we deleted files from IT1 in IT2 branch. From now on, we will commit to each branch only the corresponding files of that iteration. Also in the iteration 2 branch, the name of a folder was not correct, so we changed it.

We also detected that some of the commits made did not have the correct title message and we will fix it for next commits. (Specially in iterations branch commits)

_2. PULL REQUESTS_

Until the moment, we were not opening pull requests to the main development branch of the iterations done. This was because we wanted to make sure everyone understood the workflow of the project. From now on, we will try to open pull requests with some days of margin once an iteration is fully finished. We decided to keep this margin in order to detect any possible incident before pulling.

# MEETING #6 (01/12/2022)

This was an emergency meeting as it was not part of our plan. We decided to meet because today we finished the the testing part in lectures. This was a 30 minutes meeting to talk about testing issues among our project.

**PLANNING FOR THIS MEETING:**

```
1. Testing control
```
_1. TESTING CONTROL_

For the moment, we were not including a test part in our maven code. Although in our planning schedule we have the corresponding part to testing step, we did not do anything related to it in practice. 

We decided to add from iteration 6 to the end, a maven part related to test cases for each class developed in the iteration. These test classes will be empty and just theoretically significant to simulate the testing part of our project.

# MEETING #7 (09/12/2022)

This was a 45 minutes meeting to check the progress done as, according to the plannification, today we should have finished all the iterations. Also we re-discussed the pull requests part.

**PLANNING FOR THIS MEETING:**

```
1. Control of the work
2. Pull requests
```
_1. CONTROL OF THE WORK DONE_

We all made a brief summary about our work so far and marked as finished the iterations part. At this moment, we can consider that most of the work about iterations is done, and there will only be pending future changes once the boss provides feedback.

_2. PULL REQUESTS_

As there were some problems last week with the meetings (we could not meet), we decided to make all pending pull requests to the main development branch in the next meeting. All the members of the group agreed on this as it does not affect the overall workflow and the product.

# MEETING #8 (14/12/2022)

This was an hour and 30 minutes meeting to make some important decisions after feedback was provided to us. These enhancements were about the overall workflow of the project and releases.

**PLANNING FOR THIS MEETING:**

```
1. Pull requests (From last meeting)
2. Tags and releases
3. Classes versions
4. Workflow and versions table
```
_1. PULL REQUESTS_

In the last meeting, we agreed to accept and make all the pull requests left to be done. No issuess addressed.

_2. TAGS AND RELEASES_

In the last meeting with our boss, he said he wanted a tag for each version (feature that we were not aware of until this moment). So we added a tag for each [system version](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Configuration-plan#3-versioning) in concordance with the last commit of each associated branch. 

For the releases, re-established the date of alpha and beta due to issues created after the feedback. However, this does not affect the comercializable release, which is the most important one. To check the date of each release check the [planning](https://github.com/GonzaloArevalo0/ISO2-2022-A01/wiki/Iteration-0---UDP#6-planning-calendar).

_3. CLASSES VERSIONS_

At this point of the project, we realized that we were not versioning correctly the classes implemented in the project. So we decided to change these versions in each of the iterations along the documentation of the project. This was the major correction we were issued in the meeting with the boss.

_4. WORKFLOW AND VERSION TABLE_

The boss also demanded a table which includes an overview of the progress made along the working period of the project. This [table]() makes a relation between the iterations, components, classes, classes status and versions.