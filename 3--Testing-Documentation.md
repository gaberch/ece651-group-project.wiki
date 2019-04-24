# 1 Unit testing

## 1.1 Web App (backend and frontend)

The Django Web Framework was used for the development of the Web Application. Django provides features for establishing communication with the database, implementation of backend logic, and frontend interface for the system admin and doctors. In terms of unit testing, Django uses the Python **unittest** library to allow developers to design and automate tests.

The [table](https://docs.google.com/spreadsheets/d/1VRNMlDvfET3DMSyBxzhx4qwaB9Kp0Hr0huVz47D1X3Q/edit?usp=sharing) and figure below present the summary of the unitests for the 62 components of the Django Web Application. The architecture of a Django Web application is the result of the interaction among multiple sub-applications; therefore, the first column lists the number of components on each Django sub-application. The second column gives an estimate of how much source code is part of each sub-application, and finally, the third column summarizes the code coverage for the components on each sub-application. 

In total, **we achieve a code coverage of more than 95%** for most of the components.
<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/WebApp/web-app-unitest-summary.png" >


## 1.2 Mobile App
### Mobile Application is developed within Android Studio development environment. Android Studio has very good support for testing.
Right now, as we are mainly focused on androidSDK based communication, UI, and module design and development, we use ***AndroidJunit4*** and Android ***espresso*** framework for automated unit UI testing. While development moves forward in the future we may consider using the ***Mockito*** framework to support more JVM module testing which is not relpy on androidSDK, for example, OCR module.

The figure below summarizes the results of Android unittests coverage for all the components in the MobileApp:
<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/MobileApp/overall_coverage.png">

The figure below summarizes the result of Android unittests coverage for each component in the MobileApp:

<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/MobileApp/all-app-summary.png" width="600">

Additionally, we can look at an example of the unitest report for Mobile App below:
<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/MobileApp/TestSummaryAll.png">

### Testing Environment Setup 
#### For JUnit Testing
* In the Android Studio project, local unit tests source files need to store at this location module-name/src/test/java/. This directory already exists when a new project was created.
* Configure dependencies setup within Gradle script build.gradle file

> `dependencies {`
> `...`
>    `testImplementation 'junit:junit:4.12'`
> `...`
> `}`

#### For Espresso - UI Testing
* In the Android Studio project, local unit tests source files need to store at this location module-name/src/androidTest/java/. This directory already exists when a new project was created.
* Dependencies setup within Gradle script build.gradle file for Espresso framework. 

>  `dependencies {`
> `...`
>    androidTestImplementation 'androidx.test.espresso:espresso-core:3.1.0-alpha4'
>    androidTestImplementation 'com.android.support.test.espresso:espresso-contrib:2.2.2'
> `...`
> `}`

#### For Generating Unit Test Report and Coverage Report
* Dependencies setup within Gradle script build.gradle file for Espresso framework.
> `android {`
> `...`
>   `testOptions {`
>       `unitTests.returnDefaultValues = true`
>   `}`
> `...`
> `}`

##### Testing Example
* Here is an example of the signupactivity test, it shows how the testing script is interaction with actual signupactivity java class. 
>  `public class SignupActivityTest {`

>     `@Rule`
>     `public ActivityTestRule<SignupActivity> mActivityRule = new ActivityTestRule<>(SignupActivity.class);`

>     `@Test`
>     `public void user_signup() throws InterruptedException {`
>         `onView(withId(R.id.userName)).perform(typeText("testpatient1"));`
>         `onView(withId(R.id.password)).perform(typeText("genericpassword"));`
>         `onView(withId(R.id.sign_in_button)).perform(click());`
>     `}`
> `}`

In this example, the test function ***user_signup*** is setting username and password to editview on signup activity, and then perform click action on sig_in_button of signupactivity. By doing these actions, the function operates signup activity automatically on an android emulator or android phone. The result of signup activity function will be shown on message box on android device. The developer also could check network transaction data to make sure the mobile app is interactive with the server correctly. 

# 2 Integration Testing

## 2.1 Web App (Backend) & Mobile App
In this test, we confirm that a patient who has received authentication credentials can log in in the mobile app, input a health record, and see his/her previous health records. All communication between the Mobile App and the Web App (backend) is done through the API.

### Preconditions
* Patient profile already created in the system by the system admin. Including contact details, username, and password.
* Patient profile associated with a doctor in the system.
* Patient with the MobiHealth App already installed in a compatible Android device.

### Postconditions
* Multiple health registries were added by the patient into the system, all linked to his/her profile.
* The registries are stored as persistent data into the database.

<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/MobileApp/init-test1-summary.png" >



## 2.2 Web App (Backend) & Web App (Frontend)
In this test, we confirm that a doctor who has received authentication credentials can login in the mobile app, see a list of his/her patients, and look at the health records of any of those patients in more detail.

### Preconditions
* Doctor profile already created in the system by the system admin. Including contact details, assigned patients, username, and password.
* Health records data from a patient associated with this doctor.

### Postconditions
* The doctor signs in successfully into the system using his/her username and password.
<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/WebApp/int-t2-doc-login.png" width="500">

* The doctor sees a dashboard with a list of the patients he/she is monitoring.

<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/WebApp/int-t2-dashboard.png" width="300"> <img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/WebApp/int-t2-dash-meredith.png" width="300">

* The doctor can see the health records of a specific patient by pressing a button beside the patient's name.
<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/WebApp/int-t2-meredith-records.png" width="500">


# 3 System testing

For the system testing, we created dummy data for five doctors who are monitoring a total number of 15 patients. For all patients, we also added specific health records. Then we went on and tested the whole system to verify that all of the features ranked as of high importance and priority during the requirements specification stage work properly.

### Preconditions
* The whole system is correctly deployed in the CI platform and hosted in Heroku.
* The dummy data is ready, including usernames and passwords, and the relations between doctors, patients, and health records are all consistent.

### Postconditions
* All the users, including doctors and patients were created into the system by the system admin.
* All relations between doctors and patients were set up by the system admin.
* All users received usernames and passwords to access the web app (doctors) or mobile app (patients) accordingly.
* All health records were inserted by the users using the mobile app.
* Interactions of both doctors and patients with the system, to input and retrieve data successfully trigger the right functionalities and provide consistent and complete data when compared to the dummy dataset.

### Functionalities evaluated in the system tests

Feature | Business importance | Priority | System tested | Correct functionality
--| -- | -- | -- | --
(1) A system admin manages user profiles in the system | **10** | **High**| :heavy_check_mark: | :heavy_check_mark:
(2) Doctors access tabular health information of assigned patients | **10** | **High** | :heavy_check_mark: | :heavy_check_mark:
(3) Patients submit their heart rate and blood pressure into a mobile app | **10** | **High** | :heavy_check_mark: | :heavy_check_mark:

The table below shows what the system admin can see when retrieving the complete list of doctors and patients inserted into the system, the first user in the list is the system admin.

<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/WebApp/all-users-created.png" >

Additionally, for testing the system admin features, we create four users and then proceed to delete them using the system admin interface and authorization level.
<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/WebApp/fout-test-users-to-delete.png" >

Below we see an example of the system admin deleting a user profile.
<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/WebApp/deleting-one-user.png" width="500">

And as a final result, we confirm that only the 20 users in the dummy dataset and the system admin remain.
<img src="https://github.com/ece651-winter2019/ece651-group-project/blob/adding-testing-summary-wiki/Softdev-lifecycle/Testing/WebApp/resulting-21-users.png" >





