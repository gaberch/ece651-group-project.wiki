# Software Requirements Specification
## For MobiHealth
Version 1.0 approved

Prepared by G. Richard, A. Kulas, J. Carillo, T. Liu, S. Akuma, A. Ahmed

University of Waterloo

January 28, 2019

Table of Contents
=================
  * [Revision History](#revision-history)
  * [Introduction](#1-introduction)
    * 1.1 [Purpose](#11-purpose)
    * 1.2 [Document Conventions](#12-document-conventions)
    * 1.3 [Intended Audience and Reading Suggestions](#13-intended-audience-and-reading-suggestions)
    * 1.4 [Product Scope](#14-product-scope)
    * 1.5 [References](#15-references)
  * [Overall Description](#2-overall-description)
    * 2.1 [Product Perspective](#21-product-perspective)
    * 2.2 [Product Functions](#22-product-functions)
    * 2.3 [User Classes and Characteristics](#23-user-classes-and-characteristics)
    * 2.4 [Operating Environment](#24-operating-environment)
    * 2.5 [Design and Implementation Constraints](#25-design-and-implementation-constraints)
    * 2.6 [Assumptions and Dependencies](#26-assumptions-and-dependencies)
  * [External Interface Requirements](#3-external-interface-requirements)
    * 3.1 [User Interfaces](#31-user-interfaces)
    * 3.2 [Hardware Interfaces](#32-hardware-interfaces)
    * 3.3 [Software Interfaces](#33-software-interfaces)
    * 3.4 [Communications Interfaces](#34-communications-interfaces)
  * [System Features](#4-system-features)
    * 4.1 [System Feature 1](#41-system-feature-1)
    * 4.2 [System Feature 2](#42-system-feature-2)
    * 4.2 [System Feature 3](#43-system-feature-3)
  * [Other Nonfunctional Requirements](#5-other-nonfunctional-requirements)
    * 5.1 [Performance Requirements](#51-performance-requirements)
    * 5.2 [Safety Requirements](#52-safety-requirements)
    * 5.3 [Security Requirements](#53-security-requirements)
    * 5.4 [Software Quality Attributes](#54-software-quality-attributes)
    * 5.5 [Business Rules](#55-business-rules)
  * [Other Requirements](#6-other-requirements)
* [Appendix A: Glossary](#appendix-a-glossary)
* [Appendix B: Analysis Models](#appendix-b-analysis-models)
* [Appendix C: To Be Determined List](#appendix-c-to-be-determined-list)




## Revision History
| Name | Date    | Reason For Changes  | Version   |
| ---- | ------- | ------------------- | --------- |
|      |         |                     |           |
|      |         |                     |           |
|      |         |                     |           |

## 1. Introduction
### 1.1 Purpose 
The purpose of this document is to present a detailed description of MobiHealth developed as part of ECE651 course project at University of Waterloo. It will illustrate the purpose and features of the software, the interfaces of the software, what the software will do and the constraints under which it must operate. This document is intended for users of the software and also potential developers.

### 1.2 Document Conventions
This document was created based on the IEEE template for System Requirement Specification Documents.

### 1.3 Intended Audience and Reading Suggestions
* People at risk of high blood pressure and people interested in monitoring their blood pressure
* Doctors interested in using this app as a tool to better understand their patient's blood pressure fluctuation 

### 1.4 Product Scope
MobiHealth is a tool that people can use to track their blood pressure over time as well as providing this information to their family doctor to be used as a tool to provide further insight into the health metrics of their patients. Users can access their own user profiles to be used as the basis for tracking their personal health metric. Patients and their respective doctors can view the health metrics data via visual illustrations as well as in table format.

### 1.5 References

[[1](https://github.com/ece651-winter2019/ece651-group-project)] MobiHealth GitHub page

[[2](https://web.cs.dal.ca/~hawkey/3130/srs_template-ieee.doc)] IEEE Software Requirements Specifications Template

[[3](http://www.cse.chalmers.se/~feldt/courses/reqeng/examples/srs_example_2010_group2.pdf)] IEEE Software Requirements Specifications Example


## 2. Overall Description

### 2.1 Product Perspective

MobiHealth was developed for patients who are interested in tracking their own blood pressure or family doctors interested in gaining a greater insight into the blood pressure behavior of their respective patients. This is a stand-alone product that is not meant to be combined with other software tools providing similar capabilities. A simple diagram of the overall system can be seen below.
![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Planning/Images/overall_system.png)
Figure 1: Simple diagram of MobiHealth's overall system

### 2.2 Product Functions

#### 2.2.1 Patient on Mobile App

When opening the mobile app, a form will appear for the patient to enter their unique login credentials, consisting of a unique username and password created by admin. Filling out these forms with the appropriate credentials and pressing the Login button would bring the user to a page showing their user profile information consisting of the following:
* First name
* Last name
* Date of Birth
* Gender
* Height
* Contact Email
* Phone Number
* Home address consisting of street, city, state/province, country and postal code

The patient would then be able to navigate to another page to record their current health status metrics such as:
* Weight
* Heart Rate
* Systolic Blood Pressure
* Diastolic Blood Pressure

On this page, once all data has been filled out correctly, a "Submit" button will record this data to their personal profile database.

#### 2.2.2 Doctor on Web App

When navigating to the web app, a form will appear for the doctor to enter their unique login credentials, consisting of a unique username and password created by the system administrator. Filling out these forms with the appropriate credentials and pressing the Login button would bring the user to a page showing their user profile information consisting of the following:
* First Name
* Last Name
* Contact Email
* Phone Number
* Home address consisting of street, city, state/province, country and postal code

The doctor would then be able to navigate to access the personal information of a specific patient assigned to them. The doctor would not be able to access patient information that is not assigned to them. With the appropriate access, the doctor would also be able to access the patient's recorded health metrics (systolic pressure, diastolic pressure, heart rate and weight). The data could be presented in a graphical format or in a table format. 

The doctor would not be able to alter any of the patient's data.

#### 2.2.3 Admin on Web App

When navigating to the web app, a form will appear for the administrator to enter their unique login credentials, consisting of a unique username and password created by admin. Filling out these forms with the appropriate credentials and pressing the Login button would bring the user to a page showing a general dashboard consisting of the following functions:
* New profile: Create a new user profile and assign the appropriate access. This profile creation would cover both patient and doctor users.
* Assign patient to a doctor: Assign/Remove a patient to/from a doctor's profile
* Remove profile: Delete a user profile
* Modify user type: Modify the access for a specific profile

### 2.3 User Classes and Characteristics

There are **three types of users** that are intended to interact with the system: patient users of the mobile application, doctor users for the web application and administrators for the web application. Each of the three types of users have a different use characteristic of the system and therefore will have separate requirements.

**The patient** mobile app users are intended to only access their personal data, health metric data and record new data for their health metrics.

**The doctor** web app users are intended to have access to their own personal information, their assigned patients' personal information and recorded health metrics. Doctors cannot access patient information that has not been assigned to their profile.

**The system admin** web app users are intended to be given control of all profiles in the system, being capable of creating new profiles, assigning appropriate access to each profile, deleting old profiles and assigning patient profiles to doctor profiles.

### 2.4 Operating Environment

The front end mobile app will be intended to operate in Android Operating System. It shall be made compatible will all currently supported versions of the Android Operating System.

The front end web application will be designed to operate in the following web browsers: Firefox, Google Chrome, Microsoft Edge and Safari.

The back end for both the mobile app and web app will be created to be compatible with Linux OS, Ubuntu 18.04.1 LTS.

### 2.5 Design and Implementation Constraints

The mobile phone and computer using the mobile app and web application, respectively, must have an internet connection when in use.

Both the web application and mobile application will be constrained by the capacity of the database. Since the database is shared between the two apps, it may be forced to queue incoming requests and therefore increase time delay until appropriate data is fetched for the requested user.

The web app and mobile app must implement, at the very least, a user authentication process that keeps the user's credentials hidden at all times.

All modules using the same programming language shall follow the same coding style guide.

All documentation shall be written in the English language.

### 2.6 Assumptions and Dependencies

For the purpose of this software solution, it is assumed that the cell phones using the mobile app will have enough hardware resources available for the mobile application to work as expected.

For the purpose of this software solution, it is assumed that the computers used for the web app will have enough hardware resources available for the web application to work as expected.

## 3. External Interface Requirements

### 3.1 User Interfaces

For the purpose of the first version of the product, the first page of the mobile app will include blank forms for login using username and password as well as the systolic and diastolic blood pressure measurements to be recorded. If the username and password is entered correctly, the systolic and diastolic data entered in the blank forms will be recorded to the database related to the respective user. The figure below shows a representation of the first page of mobile app for the first version can be seen below.

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%202.jpg)
Figure 2: First prototype phone app page which simply consists of login credentials and blood pressure data to be sent to the database

For the second iteration of the mobile app, the user will initially login using their username and password (Figure 3). Once successfully authenticated, the user will be automatically brought to the user profile's personal information (Figure 4). The user will have menu options to retrieve their previously recorded health metrics or to record a new reading.
Taking a new reading: 
When clicking the "New Reading" button, the user will be taken to a new page where they will be able to record their weight, heart rate, systolic and diastolic blood pressure. (Figure 5) Once the submit button is pressed, if the data was entered correctly, the current time stamp will be added to the data that was recorded.
Viewing previous readings:
When clicking the "View Previous Readings" button, the user will be brought to a new page where they will be prompted to enter the time interval of the data that they are looking to retrieve. Once retrieved, the user will have the option of choosing if the data will be in text form or graph form. (Figure 6 and Figure 7)

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%203.jpg)
Figure 3: Initial mobile app page prior to logging in

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%204.jpg)
Figure 4: Personal profile page that appears when a patient logs into their account

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%205.jpg)
Figure 5: Mobile App page where patient has the opportunity to record new data.

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%206.jpg)
Figure 6: Representation of previously recorded data in table format

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%207.jpg)
Figure 7: Representation of previously recorded data in graph format

The web application would have a login page requesting the user to login either as a doctor or an administrator as seen in the figure below.

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%208.jpg)
Figure 8: Web application login page for both the administrator and doctor users

A doctor would be able to login into their user profile by choosing the appropriate sign in option (login as doctor) and inputting their assigned username and password. Once authenticated, the web application would bring the user to their own personal profile. (Figure 9) From this profile, the doctor would be able to access the personal information for any patient profile assigned to them. To access this information, the doctor can navigate to a menu that would contain all assigned patients (as seen to the right of figure 9) where a click on the patient's name would navigate the user to the patient's personal profile information. (Figure 10) On this page, the doctor would then be able to navigate to the patient's recorded health metrics. When viewing the health metrics, the user would have the option of either viewing the patient data in a table or as a graphical illustration. (Figure 11 and Figure 12)

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%209.jpg)
Figure 9: Representation of the user profile page of a doctor user

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%2010.jpg)
Figure 10: Representation of what a doctor user sees when navigating to a patient's information

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%2011.jpg)
Figure 11: Representation of what is shown to a doctor when looking at the patient's recorded data in table format.

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%2012.jpg)
Figure 12: Representation of what is shown to a doctor when looking at the patient's recorded data in graphical format.


An administrator would be able to login into their user profile by choosing the appropriate sign in option (login as admin) and inputting their username and password. Once authenticated, the web application would bring the user to a dashboard consisting of various functions mentioned in section 2.2. Figures 13 to 17 show the menu options for each administrator function.

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%2013.jpg)
Figure 13: Representation of administrator dashboard when initially signing in

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%2014.jpg)
Figure 14: Representation of web app page when creating a new profile

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%2015.jpg)
Figure 15: Representation of web app page when assigning a patient profile to a doctor profile

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%2016.jpg)
Figure 16: Representation of web app page when deleting a profile

![](https://github.com/ece651-winter2019/ece651-group-project/blob/master/Softdev-lifecycle/Requirements/Images/Req%20Spec%20-%20Figure%2017.jpg)
Figure 17: Representation of web page when re-assigning user access

### 3.2 Hardware Interfaces

Since neither the mobile application or the web application have any designated hardware, there are no direct hardware interfaces necessary to mention.

### 3.3 Software Interfaces

MobiHealth requires an Android operating system with long term support to be working on the mobile device in order for the mobile app to run properly. The web application will need the latest version of Microsoft Edge, Safari, Google Chrome or Firefox to run as expected.

The back end of both applications are built using Django Web Framework on a Linux - Ubuntu 18.04.1 LTS operating system. The database used is MySQL, the cloud hosting service used is Heroku. 

The web application is built using Django templates in conjunction with CSS and HTML and the mobile application is built using Android Studio.


### 3.4 Communications Interfaces

MobiHealth requires an internet connection to install latest updates to mobile app or web app. The communication between the major modules (ie. database, django apps and web app) will be achieved via REST APIs using JSON file formats. The APIs are built using Django's REST framework.

## 4. System Features

The system features are designed with the purpose of addressing the features highlighted in the user stories.

User | User story |
--|--|
Sys Admin | As a system admin using the web application, I want to manage all the user profiles in the database, which includes creating, editing, or deleting any user profile|
Doctor | As a doctor using the web application, I want to see the list of patients I am monitoring, pick any and have a tabular report of his/her health variables|
Patient | As a patient using the mobile app, I want to fill a form with my blood pressure and heart rate and submit it by pressing a button |

Initially, the MobiHealth system is decomposed into multiple features which in turn are further decomposed into functional requirements. Every feature is graded according to two criteria: business importance and ease of realization. Where one (1) means low and ten (10) means high. **The minimum viable product (MVP) for this system will include any features with business importance equal to ten** (10). Additional features with lower business importance will be considered for future releases of the system depending on the user input and available resources.

Feature | Business importance | Ease of realization | Priority
--| -- | -- | --
(1) A system admin manages user profiles in the system | **10** | 7 | **High**
(2) Doctors access tabular health information of assigned patients | **10** | 6 | **High**
(3) Patients submit their heart rate and blood pressure into a mobile app | **10** | 6 | **High**
(4) Doctors see a figure of health variables over time | 7 | 8 | Medium
(5) Patients see a figure of their health variables over time | 6 | 8 |Medium
(6) Patients can input a picture instead of digitizing their health variables | 2 | 1 | Low

Only the features with high priority will be considered in detail at this stage.

### 4.1 System Feature 1: An administrator manages users profiles in the system

#### 4.1.1   Description and Priority

Feature 1 is of high priority for the business. Before any other user accesses or uses of the system, an administrator should be able to create profiles for the initial set of users, which includes both doctors and patients. The profile information related to the system administrator, the doctors, and the patients should be preserved in a long term storage system. This feature has a significant risk because if it is not implemented the entire system will not be viable and will, therefore, be cancelled.

#### 4.1.2   Stimulus/Response Sequences

* System admin visits a website to access the system in a web browser
* System admin logs into the system by entering his/her credentials
* System admin sees an interface with three different options: create, edit, or delete a user profile
* System admin creates doctors or patients user profiles and assign credentials
* System admin edits doctors or patients user profiles, including credentials
* System admin deletes doctors or patients user profiles, including credentials

#### 4.1.3   Functional Requirements

Req-ID | Functional requirement
--|--
1.1 | A storage system is required to preserve all users information
1.2 | The system will consist of an application that allows the admin to log in using credentials
1.3 | The system will offer the admin an interface to create a doctor profile with specific credentials
1.4 | The system will offer the admin an interface to create a patient profile with specific credentials
1.5 | The system will offer the admin an interface to edit a doctor profile
1.6 | The system will offer the admin an interface to edit a patient profile
1.7 | The system will offer the admin an interface to delete any profile

### 4.2 System Feature 2: Doctors access tabular health information of assigned patients

#### 4.2.1   Description and Priority

Feature 2 is of high priority for the business. A doctor should be able to log in into the system by using his/her credentials and then look at the health information of the patients under his/her supervision. Once the doctor log into the system he/she can select a particular patient and see a tabular report that includes blood pressure and heart rate. This feature has a significant risk because if it is not implemented the entire system will not be viable and will, therefore, be cancelled.

#### 4.2.2   Stimulus/Response Sequences

* Doctor visits a website to access the system in a web browser
* Doctor logs into the system by entering his/her credentials
* Doctor sees a list of the patients under his/her supervision
* Doctor selects a patient from the list
* Doctor sees a tabular report that includes blood pressure and heart rate

#### 4.2.3   Functional Requirements

Req-ID | Functional requirement
--|--
2.1 | A web application will allow the doctors to log in using credentials
2.2 | The doctors can see a list of the patients he/she is supervising
2.3 | The doctors can select one patient at a time and request his/her information
2.4 | The system will show a tabular report that includes blood pressure and heart rate

### 4.3 System Feature 3: Patients submit their heart rate and blood pressure into a mobile app

#### 4.3.1   Description and Priority

Feature 3 is of high priority for the business. A patient should be able to log in into a mobile app by using his/her credentials. Then the patient fills a form to submit his/her current measurements of blood pressure and heart rate. This feature has a significant risk because if it is not implemented the entire system will not be viable and will, therefore, be cancelled.

#### 4.3.2   Stimulus/Response Sequences

* Patient installs the mobile app
* Patient logs into the app by entering his/her credentials
* Patient fills a form that includes two fields: blood pressure and heart rate
* Patient submits the information by pressing a button

#### 4.3.3   Functional Requirements

Req-ID | Functional requirement
--|--
3.1 | A mobile app will allow the patient to log in using credentials
3.2 | The patient can fill a form that includes two fields: blood pressure and heart rate
3.3 | A button should be available for the patient to submit the information

To build the minimum viable product, the system should implement features number one, two, and three. These three features have a total of 14 functional requirements.

## 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements

* **Speed** - The system will have a response time of less than 1 second for any given operation, including those performed by the system admin, the doctor, or the patient
* **Availability** - The system will not be unavailable for more than 10 minutes per month
* **Throughput** - The system will handle transactions of up to 2000 users without reduction in the speed

### 5.2 Safety Requirements

* **Backups** - The system must have a backup mechanism to guarantee a probability of <0.05% of data loss
* **Power supply** -  The system must guarantee a continuous power supply to keep the servers up at least 99.9% of time

### 5.3 Security Requirements

* **Authentication** - Only authorized users can access data and the level of access must be controlled by assigning credentials to user profiles
* **Confidentiality** - All the data must be encrypted to prevent unauthorized use in case of a data leak

### 5.4 Software Quality Attributes

All of the software that makes the product must follow software engineering principles in the following preference:

* Availability
* Correctness
* Testability
* Maintainability
* Usability

Other principles that should be observed are: adaptability, flexibility, interoperability, portability, reliability, reusability, and robustness. **Specific details on these requirements will be added soon**.

### 5.5 Business Rules
TBD

## 6. Other Requirements
TBD

### Appendix A: Glossary
TBD

### Appendix B: Analysis Models
TBD