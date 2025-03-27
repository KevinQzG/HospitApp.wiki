# QA and Testing Sprint 1

## Content Table

- [Unit Testing](#unit-testing)
- [Static Code Analyzer](#static-code-analyzer)
- [Functional Testing](#functional-testing)
    - [Results](#results)
- [Non-Functional Testing or Usability Testing](#non-functional-testing-or-usability-testing)
    - [Usability LightHouse](#usability-lighthouse)
    - [Usability Test Form](#usability-test-form)
        - [User-Centered Design](#user-centered-design)
        - [Creativity and Innovation](#creativity-and-innovation)
        - [Viability](#viability)
        - [Esthetics Quality of the Application](#esthetics-quality-of-the-application)
        - [Results](#results-1)
- [Error Reporting](#error-reporting)

## Unit Testing

For the unit testing, we used the Jest framework to test the backend of the application. The tests were written by Juan Felipe Restrepo. Julián Mejía also wrote some tests for his respective user stories. The tests were written for the following user stories:                                                                                                                                       

### Results

![Unit Testing Results](./img/Deliverable%201/testing/unit-testing-results.png)

## Static Code Analyzer

We implemented ESLint as our static code analyzer which executes when a pull request for merging to the main branch is uploaded or a merge to the main branch is uploaded. Reports of this tool can be watched at the following page: [ESLint Reports](https://github.com/KevinQzG/HospitApp/actions/workflows/eslint.yml)

This was the [last report](https://github.com/KevinQzG/HospitApp/actions/runs/13858566295) of this tool for this sprint. We had a lot of errors reported by this tool, which we will correct for the next sprint. 

## Functional Testing

| Tester | User Story | Test ID  | Test Name | Preconditions | Step | Action | Expected Result | Status | Comments | Environment |
|-----|--|---|---|---|---|---|---|---|---|---|
| Kevin Quiroz | FR01 | Test01 | Filter IPSs | None | 1 | Enter to the main page at https://hospitapp.vercel.app/ | The home page should render with a Buscar button in the middle of the page. | Passed | None |  Mac (Server) - Client (Google Chrome and Safari, Mac) |
| | | | | | 2 | Click on the "Buscar" Button | The application should redirect to a page where filter fields can be selected and IPSs can be watched. | Passed | None |  Mac (Server) - Client (Google Chrome and Safari, Mac) |
| | | | | | 3 | Select the "EPS" options (1 or many) you want to filter IPSs with, "Specialties" options (1 or many) you want to filter IPSs with, and the "distance" option (just 1) for the range of search in kilometers. All fields here are optional. | If selected one or more options for the fields, the app should show the selected options. | Passed | None |  Mac (Server) - Client (Google Chrome and Safari, Mac) |
| | | | | | 4 | Click on the "Buscar" button | The search button should display the IPSs that match with the selected options, unless the location permission haven't been accepted or rejected, which will display a pop up asking about it. | Passed | None |  Mac (Server) - Client (Google Chrome and Safari, Mac) |
| | | | | | 5 | Accept the location permission request if wanted to use the location feature. If you don't, then don't accept it. | The system should show the IPSs that matched the specified filters and location if accepted | Not Passed | When the location is not permitted an error message is shown, instead of the IPSs that matched the other fields. The reported bug was in the Bug 01. *Additional Note:* This bug was already fixed by Juan Felipe Restrepo.<br><br>Additionally, another bug 02 was found. The distance doesn't match the actual distance to the IPS because the user coordinates are not as accurate as the system needs them to be. This bug 02 should be fixed by Kevin Quiroz. *Additional Note:* This bug was already fixed by Kevin Quiroz. | Mac (Server) - Client (Google Chrome and Safari, Mac) |
| Kevin Quiroz | FR03 | Test02 | Get IPS Details | None | 1 | Enter to the main page at https://hospitapp.vercel.app/ | The home page should render with a Buscar button in the middle of the page. | Passed | None |  Mac (Server) - Client (Google Chrome and Safari, Mac) |
| | | | | | 2 | Click on the "Buscar" Button | The application should redirect to a page where filter fields can be selected and IPSs can be watched. | Passed | None |  Mac (Server) - Client (Google Chrome and Safari, Mac) |
| | | | | | 3 | Select the "EPS" options (1 or many) you want to filter IPSs with, "Specialties" options (1 or many) you want to filter IPSs with, and the "distance" option (just 1) for the range of search in kilometers. All fields here are optional. | If selected one or more options for the fields, the app should show the selected options. | Passed | None |  Mac (Server) - Client (Google Chrome and Safari, Mac) |
| | | | | | 4 | Click on the "Buscar" button | The search button should display the IPSs that match with the selected options, unless the location permission haven't been accepted or rejected, which will display a pop up asking about it. | Passed | None |  Mac (Server) - Client (Google Chrome and Safari, Mac) |
| | | | | | 5 | Accept the location permission request if wanted to use the location feature. If you don't, then don't accept it. | The system should show the IPSs that matched the specified filters and location if accepted | Passed | None |  Mac (Server) - Client (Google Chrome and Safari, Mac) |
| | | | | | 6 | Click in the name of any IPS | The system should redirect the user to a page where the details of an IPS are shown. | Passed | None |  Mac (Server) - Client (Google Chrome and Safari, Mac) |
| Juan Felipe Restrepo | FR08 | Test03 | Redirect to Waze and Maps | None | 1 | Enter to the main page at https://hospitapp.vercel.app/ | The home page should render with a Buscar button in the middle of the page. | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 2 | Click on the "Buscar" Button | The application should redirect to a page where filter fields can be selected and IPSs can be watched. | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 3 | Select the "EPS" options (1 or many) you want to filter IPSs with, "Specialties" options (1 or many) you want to filter IPSs with, and the "distance" option (just 1) for the range of search in kilometers. All fields here are optional. | If selected one or more options for the fields, the app should show the selected options. | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 4 | Click on the "Buscar" button | The search button should display the IPSs that match with the selected options, unless the location permission haven't been accepted or rejected, which will display a pop up asking about it. | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 5 | Accept the location permission request if wanted to use the location feature. If you don't, then don't accept it. | The system should show the IPSs that matched the specified filters and location if accepted | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 6 | Click in the name of any IPS | The system should redirect the user to a page where the details of an IPS are shown. | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 7 | Click on the Maps or Waze icon | The system should redirect the user to the Maps or Waze app or page with the instructions for going to the IPS | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| Juan Felipe Restrepo | FR05 | Test04 | Log in | User available in HospitApp's platform | 1 | Enter to the main page at https://hospitapp.vercel.app/ | The home page should render with a Buscar button in the middle of the page. | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 2 | Click on the "Iniciar Sesión" Button | The application should redirect to a page where the user can login with his email and password, google, facebook or apple | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 3 | Fill the email and password fields. This step is optional if you want to log in with facebook, google or apple | Field with the email filled by the user and password, which is not shown by default | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 4 | Click on the "Iniciar Sesión" button below the email and password fields. Or select the google, facebook or apple button to log in with any of those applications (When one of this options is selected, the user must answer or continue with the additional steps of each application) | If the inserted credentials are correct and login is successful, the user should be redirected to the home page, where the "Iniciar Sesión" button is replaced by a "Cerrar Sesión" button; besides, the browser DevTools should have a session created for the user. If credentials are wrong, the user should see a error message in the login page indicating that the credentials are wrong. | Passed | This functionality has been implemented for this sprint without session handling, but the user and password are verified in the application | Linux (Server) - Client (Edge, Windows 11) |
| Juan Felipe Restrepo | FR05 | Test05 | Sign Up | If want to Sign Up with Google, Facebook or Apple the account for each application | 1 | Enter to the main page at https://hospitapp.vercel.app/ | The home page should render with a Buscar button in the middle of the page. | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 2 | Click on the "Iniciar Sesión" Button | The application should redirect to a page where the user can login with his email and password, google, facebook or apple | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 3 | Click in any of the Facebook, Google or Apple button. This step is optional, if done the test ends here and you should continue with the additional steps of each application | The system should show a pop up confirming the account creation and after 5 seconds the user should be redirected to the home page as a logged user | Not Passed | Julian hasn't implemented this functionality | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 4 | Click on the "Crear Cuenta" button on the log in fields | The user should be redirected to a page where a user can be created with email, password, phone and eps. The Facebook, Google and Apple buttons are included in this page too | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 5 | Fill all the fields (email, phone, eps and password) | The system should show the inserted data in the fields and the password as dots representing the number of characters | Passed | None | Linux (Server) - Client (Edge, Windows 11) |
| | | | | | 6 | Click on the "Confirmar Datos" button below the sign up fields | The system should show a pop up confirming the account creation and after 5 seconds the user should be redirected to the home page as a logged user | Passed | This functionality has been implemented for this sprint without session handling, but the user is created in the database. | Linux (Server) - Client (Edge, Windows 11) |

## Non-Functional Testing or Usability Testing

### Usability LightHouse

For every page or route of the application, we used the LightHouse tool to test the usability of the application. The tests were performed by Kevin Quiroz and Juan Felipe Restrepo. Every page was with perfect results 100% in all the categories, except for the IPS results page, which had a 98% in the performance category. The results were shared with the team to improve the application.

![Usability LightHouse Results](./img/Deliverable%201/testing/usability-lighthouse-results.jpeg)

### Usability and ATest Form

[Usability Test Form](https://forms.office.com/Pages/ResponsePage.aspx?id=XrX3mb6ce0aBQ5GXgpGK-9kU1oJmNcZFlJD1IaX516RUMEZMUEZHUE1ZUDRNVUk3U0RMOFRMMFhDWi4u)

We implemented a form to collect feedback from users about the application. The form was created by Juan Felipe Restrepo. We asked the user to rate his experience from 1 to 5, where 1 is the worst experience and 5 is the best experience. We also asked the user to provide feedback about the application with optional comments for each rating. The form was shared with friends and family to collect feedback.

#### User-Centered Design

We used the form for knowing the user's opinion about the usability of the application. This section of the form focuses on the easiness of the application, if a user was able to use the application without any help. Not only that, but also if the user was able to find the information that he was looking for. These section asks the user to rate the process of finding an IPS, the process of filtering IPSs, the process of logging in, and the process of signing up.

![Preview User-Centered Design](./img/Deliverable%201/testing/design-form.png)

#### Creativity and Innovation

This section of the form focuses on the creativity and innovation of the application. This section asks the user to rate the first impression of the application, the innovation of the application, and the creativity of the application.

![Preview Creativity and Innovation](./img/Deliverable%201/testing/creativity-form.png)

#### Viability

This section of the form focuses on the viability of the application. This section asks the user to rate the usefulness of the application, the viability of the application, the realism of the application, and the potential of the application.

![Preview Viability](./img/Deliverable%201/testing/viability-form.png)

#### Esthetics Quality of the Application

This section of the form focuses on the esthetics quality of the application. This section asks the user to rate the esthetics quality of the application, the visual design of the application, the visual appeal of the application and the ux/ui design of the application.

![Preview Esthetics Quality of the Application](./img/Deliverable%201/testing/ux-form.png)

#### Results

The results of the form were collected and analyzed by Juan Felipe Restrepo. The results were positive, with an average rating of 4.5 out of 5. The feedback was shared with the team to improve the application.

![Reported Results](./img/Deliverable%201/testing/results-form.png)
[Excel with Reported Results](https://eafit-my.sharepoint.com/:x:/g/personal/jfrestrepb_eafit_edu_co/EbvwxkvfZWxCuL-czpQOtP0B95DOUAm2Xka30Jr-Vwfg4w?e=cAC7AT)

# Error Reporting 

## Bug 01: Geolocation Error in IPS Filter
[Reported Bug in Backlog](https://github.com/users/KevinQzG/projects/5/views/1?pane=issue&itemId=100699802&issue=KevinQzG%7CHospitApp%7C29)

###  Date:
March/06/2025

### Reporter:
Kevin Quiroz

###  Category:
Filtering System

###  User Story:
**FR01 Filter IPSs**  

### Severity:
Medium

###  Priority:
High

---

###  Summary:
When filtering IPSs, if the user denies location access, the system returns an error instead of displaying all IPSs.

### Description:
Currently, when a user tries to filter IPSs but denies geolocation access, an error message appears:  
```
Error: Geolocation error: User denied Geolocation
```
Expected behavior: If the user denies location access, the system should return all IPSs stored in the database, instead of throwing an error.

###  Steps to Reproduce:
1. Go to the IPS filter page.
2. Click on the search button.
3. When prompted, deny geolocation access.
4. Observe the error message instead of a complete list of IPSs.

###  Evidences:

<img width="1510" alt="Image" src="https://github.com/user-attachments/assets/4cf601c3-7843-44f3-97d2-6213a79fceb6" />

<img width="1003" alt="Image" src="https://github.com/user-attachments/assets/103ab4b9-0248-4162-a72e-2ec13ccd21df" />


### Expected Behavior:
- If the user allows location access, show filtered IPSs based on location.
- If the user denies location access, return all IPSs stored in the database.
- No error message should appear.

###  Suggested Fix:
Modify the IPS filter logic to handle denied geolocation cases properly and return all stored IPSs when location is not provided.

---

###  Additional Notes:
- This issue affects users who do not want to share their location.
- It impacts usability, as users might assume the filter is broken.

## Bug 02: Coordinates not very Accurate in IPS Filter (FR01)
[Reported Bug in Backlog](https://github.com/users/KevinQzG/projects/5/views/1?pane=issue&itemId=101710267&issue=KevinQzG%7CHospitApp%7C34)

### Date:
March/12/2025

### Reporter:
Juan Felipe Restrepo

### Category:
Filtering System

### User Story:
**FR01 Filter IPSs**  

### Severity:
Low

### Priority:
Medium

---

### Summary:
When filtering IPSs with a maximum distance filter, the displayed IPSs do not match their actual distance from the user's location.

### Description:
Currently, when a user applies a distance filter to search for nearby IPSs, some locations are displayed with incorrect distances. For example, the filter showed "Las Americas de Envigado" as being 300 meters away when in reality, it was significantly farther.

### Steps to Reproduce:
1. Go to the IPS filter page.
2. Click on the search button.
3. Observe the distance values displayed for the IPSs.

### Evidence:
<img width="1003" alt="Image" src="https://github.com/user-attachments/assets/96397770-0a9a-4757-967c-5a44180698e6" />

### Expected Behavior:
- The IPS filter should display accurate distance values between the user and the IPS locations.
- Distance calculations should match real-world measurements.

### Suggested Fix:
- Implement high-accuracy geolocation from the JavaScript module to improve distance calculations.
- Ensure that the geolocation API is fetching the most precise user coordinates available.

---

### Additional Notes:
- This issue affects the user experience, as incorrect distances can mislead users when selecting an IPS.
- It may be necessary to check whether the current geolocation settings are using high-accuracy mode.
