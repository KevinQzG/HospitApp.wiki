# QA and Testing Sprint 1

## Tests

| Tester | User Story | Test ID  | Test Name | Preconditions | Step | Action | Expected Result | Status | Comments | Environment |
|-----|--|---|---|---|---|---|---|---|---|---|
| Kevin Quiroz | FR01 | Test01 | Filter IPSs | None | 1 | Enter to the main page at https://hospitapp.vercel.app/ | The home page should render with a search icon button in the middle of the page. | Passed | None | Linux (Servidor) - Cliente (Edge, Windows 11) |
| | | | | | 2 | Click on the "Search Icon" Button | The application should redirect to a page where filter fields can be selected and IPSs can be watched. | Passed | None | Linux (Servidor) - Cliente (Edge, Windows 11) |
| | | | | | 3 | Select the "EPS" options you want to filter IPSs with, "Specialties" options you want to filter IPSs with, and the "distance" option for the range of search in kilometers. All fields here are optional. | If selected one or more options for the fields, the app should show the selected options. | Passed | None | Linux (Servidor) - Cliente (Edge, Windows 11) |
| | | | | | 4 | Click on the "Search" button | The search button should display the IPSs that match with the selected options, unless the location permission haven't been accepted or rejected, which will display a pop up asking about it. | Passed | None | Linux (Servidor) - Cliente (Edge, Windows 11) |
| | | | | | 5 | Accept the location permission request if wanted to use the location feature. If you don't, then don't accept it. | The system should show the IPSs that matched the specified filters and location if accepted | Not Passed | When the location is not permitted an error message is shown, instead of the IPSs that matched the other fields. The reported bug was in the Bug 01. | Linux (Servidor) - Cliente (Edge, Windows 11) |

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

####  Additional Notes:
- This issue affects users who do not want to share their location.
- It impacts usability, as users might assume the filter is broken.

