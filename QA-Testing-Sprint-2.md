# QA and Testing Sprint 2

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

For the unit testing, we used the Jest framework to test the backend of the application. The tests were written by Juan Felipe Restrepo. Julián Mejía also wrote some tests for his respective user stories.                                                                                                                             

### Results

![Unit Testing Results](./img/Deliverable%202/testing/unit-testing-results.png)

## Static Code Analyzer

We implemented ESLint as our static code analyzer which executes when a pull request for merging to the main branch is uploaded or a merge to the main branch is uploaded. Reports of this tool can be watched at the following page: [ESLint Reports](https://github.com/KevinQzG/HospitApp/actions/workflows/eslint.yml)

This was the [last report](https://github.com/KevinQzG/HospitApp/actions/runs/13858566295) of this tool for this sprint. We had a lot of errors reported by this tool, which we will correct for the next sprint. 

## Functional Testing

For the functional testing, we used GitHub projects to store all the test cases and their results. The tests were written by Juan Felipe Restrepo. The tests were performed by Kevin Quiroz and Juan Felipe Restrepo. Bugs were reported from the execution of the test cases.

[Link to Test Cases View](https://github.com/users/KevinQzG/projects/5/views/15)

## Non-Functional Testing or Usability Testing

### Usability LightHouse

For every page or route of the application, we used the LightHouse tool to test the usability of the application. The tests were performed by Kevin Quiroz and Juan Felipe Restrepo. Every page was with perfect results 100% in all the categories, except for the IPS results page, which had a 98% in the performance category. The results were shared with the team to improve the application.

![Usability LightHouse Results](./img/Deliverable%202/testing/usability-lighthouse-results.jpeg)

### Usability and ATest Form

[Usability Test Form](https://forms.office.com/Pages/ResponsePage.aspx?id=XrX3mb6ce0aBQ5GXgpGK-9kU1oJmNcZFlJD1IaX516RUMEZMUEZHUE1ZUDRNVUk3U0RMOFRMMFhDWi4u)

We implemented a form to collect feedback from users about the application. The form was created by Juan Felipe Restrepo. We asked the user to rate his experience from 1 to 5, where 1 is the worst experience and 5 is the best experience. We also asked the user to provide feedback about the application with optional comments for each rating. The form was shared with friends and family to collect feedback.

#### User-Centered Design

We used the form for knowing the user's opinion about the usability of the application. This section of the form focuses on the easiness of the application, if a user was able to use the application without any help. Not only that, but also if the user was able to find the information that he was looking for. These section asks the user to rate the process of finding an IPS, the process of filtering IPSs, the process of logging in, and the process of signing up.

![Preview User-Centered Design](./img/Deliverable%202/testing/design-form.png)

#### Creativity and Innovation

This section of the form focuses on the creativity and innovation of the application. This section asks the user to rate the first impression of the application, the innovation of the application, and the creativity of the application.

![Preview Creativity and Innovation](./img/Deliverable%202/testing/creativity-form.png)

#### Viability

This section of the form focuses on the viability of the application. This section asks the user to rate the usefulness of the application, the viability of the application, the realism of the application, and the potential of the application.

![Preview Viability](./img/Deliverable%202/testing/viability-form.png)

#### Esthetics Quality of the Application

This section of the form focuses on the esthetics quality of the application. This section asks the user to rate the esthetics quality of the application, the visual design of the application, the visual appeal of the application and the ux/ui design of the application.

![Preview Esthetics Quality of the Application](./img/Deliverable%202/testing/ux-form.png)

#### Results

The results of the form were collected and analyzed by Juan Felipe Restrepo. The results were positive, with an average rating of 4.5 out of 5. The feedback was shared with the team to improve the application.

![Reported Results](./img/Deliverable%202//testing/results-form.png)
[Excel with Reported Results](https://eafit-my.sharepoint.com/:x:/g/personal/jfrestrepb_eafit_edu_co/EbvwxkvfZWxCuL-czpQOtP0B95DOUAm2Xka30Jr-Vwfg4w?e=cAC7AT)
[Summary of Reported Results](./files/reported_results_sprint_1_2.pdf)

# Error Reporting 

For the error reporting, we used GitHub Projects where a view contains all the reported bugs and issues. The issues were reported by the team member who found the bug. The issues were assigned to the team member responsible for fixing the bug. The issues were prioritized by the team to fix the most critical bugs first. The issues were closed when the bug was fixed. The issues were shared with the team to improve the application. You can see filter the reported bugs for sprint 1, 2 or 3 by looking at the `iteration` label.

[Link to Error Reporting View](https://github.com/users/KevinQzG/projects/5/views/16)