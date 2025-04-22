# QA and Testing Sprint 2

## Content Table

- [Unit Testing](#unit-testing)
- [Static Code Analyzer](#static-code-analyzer)
- [Functional Testing](#functional-testing)
- [Non-Functional Testing or Usability Testing](#non-functional-testing-or-usability-testing)
    - [Usability LightHouse](#usability-lighthouse)
    - [Usability Test Form](#usability-test-form)
        - [Objective](#objective)
        - [Methodology](#methodology)
        - [Tools for Testing](#tools-for-testing)
        - [Participants or Sample](#participants-or-sample)
        - [Responsibilities](#responsibilities)
        - [Logistics](#logistics)
        - [Session Flow](#session-flow)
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

We implemented ESLint as our static code analyzer which executes when a pull request for merging to the main branch is uploaded or a merge to the main branch is uploaded. Reports of this tool can be watched at the following page: [ESLint Reports](https://github.com/KevinQzG/HospitApp/actions/workflows/eslint.yml). We managed to correct all the errors and warnings that were reported by the tool. The report was shared with the team to improve the application.

## Functional Testing

For the functional testing, we used GitHub projects to store all the test cases and their results. The tests were written by Juan Felipe Restrepo. The tests were performed by Kevin Quiroz and Juan Felipe Restrepo. Bugs were reported from the execution of the test cases.

[Link to Test Cases View](https://github.com/users/KevinQzG/projects/5/views/15)

### Automated Functional Testing

I also configured a workflow to run cucumber and selenium for the automated functional testing. The tests were written and performed by Juan Felipe Restrepo. They were also executed in the github's virtual machine with github actions. It executes every time a pull request is uploaded to the main branch. Additionally, The tests are executed in a headless chrome browser. Every time a test fails, the report is uploaded in the action execution, in a html file named `cucumber-report.html`. The report contains the results of the tests, the screenshots of the tests, and the logs of the tests. The report is shared with the team to improve the application.

[Link to Automated Functional Testing](https://github.com/KevinQzG/HospitApp/actions/workflows/functional-testing.yml)

**Final Note**: When a functional test fails, a issue is created in the backlog as a bug which must be reviewed and detail by Juan Felipe Restrepo.

![Example of Functional Testing Report](./img/Deliverable%202/testing/cucumber-report.png)

## Non-Functional Testing or Usability Testing

### Usability LightHouse

For every page or route of the application, we used the LightHouse tool to test the usability of the application. The tests were performed by Kevin Quiroz and Juan Felipe Restrepo. Every page was with perfect results 100% in all the categories, except for the IPS results page, which had a 98% in the performance category. The results were shared with the team to improve the application.

![Usability LightHouse Results](./img/Deliverable%202/testing/usability-lighthouse-results.jpeg)

### Usability and Accessibility Test Form

[Usability Test Form](https://forms.office.com/Pages/ResponsePage.aspx?id=XrX3mb6ce0aBQ5GXgpGK-9kU1oJmNcZFlJD1IaX516RUMEZMUEZHUE1ZUDRNVUk3U0RMOFRMMFhDWi4u)

We implemented a form to collect feedback from users about the application. The form was created by Juan Felipe Restrepo. We asked the user to rate his experience from 1 to 5, where 1 is the worst experience and 5 is the best experience. We also asked the user to provide feedback about the application with optional comments for each rating. The form was shared with friends and family to collect feedback.

![Usability Test Form](./img/Deliverable%202/testing/preview-form.png)

#### Objective

The objective of this test is to know the user's opinion about the usability of the application to guarantee that the application is user-friendly, easy to use, and easy to understand. The feedback will be used to improve the application.

#### Methodology

We are going to use a no-moderated usability testing, remote testing, comparative and exploratory testing, and a survey to gather feedback from users. The survey will be shared with anonymous users of different age ranges simulating the real users of the application in a 'guerrilla' methodology. 

#### Tools for Testing

We are going to use the Microsoft Forms tool to create the survey. In addition, the tested user will just need a computer or a mobile device with an internet connection to access the survey and the web application.

#### Participants or Sample

The participants will be friends, family of the team members and anonymous users of different age ranges. 

#### Responsibilities

- **Moderator**: Each member of the team will be a moderator of the test session. Each moderator will send the link to the form with a short description of the purpose and the link of the web-page.
- **Final Users**: we will have as minimum a number of 3 final users per test session.

#### Logistics

- **Date**: To be defined
- **Place**: Remote
- **Duration**: 10 - 15 minutes
- **Hours**:
    - 12-2 PM
    - 6-8 PM

#### Session Flow

1. The moderator will share the survey with the final users with a short explanation of the purpose of this activity and a context of the application. 
2. Final user will answer the first part of the survey without using the application before. 
3. Final user will interact with the application.
4. Final user will answer the rest of the survey based on their experience. 
5. Once the final user finishes, the moderator will thank the user. 

#### Pre-use Study

We used the form for knowing the user age range, usage of internet when looking for IPSs, and the important features that the user looks for when looking for IPSs. This section of the form focuses on the user's experience when looking for IPSs before using the application.

![Preview Pre-use Study](./img/Deliverable%202/testing/pre-use-study-form.png)

#### User-Centered Design

We used the form for knowing the user's opinion about the usability of the application. This section of the form focuses on the easiness of the application, if a user was able to use the application without any help. Not only that, but also if the user was able to find the information that he was looking for. These section asks the user to rate the process of finding an IPS, the process of filtering IPSs, the process of logging in, and the process of signing up.

![Preview User-Centered Design](./img/Deliverable%202/testing/design-form.png)

**Hypothesis**:

1. If we add the filters and a search button at the home page, the user will be able to find the needed IPS in less than 2 minutes.
2. If users already look for IPSs, they will be able to select the desired IPS easy and fast, and retrieve useful information about the IPS to make a decision.
3. If we have a button to sign up inside the log in page, the user will be able to sign up easily.
4. If we have a button to log in in the navbar, the user will be able to log in easily and in less than 1 minute.

#### Creativity and Innovation

This section of the form focuses on the creativity and innovation of the application. This section asks the user to rate the first impression of the application, the innovation of the application, and the creativity of the application.

![Preview Creativity and Innovation](./img/Deliverable%202/testing/creativity-form.png)

**Hypothesis**:

1. If we have a modern and clean design, the user will have a good first impression of the application.
2. If we have a modern and clean design, the user will perceive the application as innovative.

#### Viability

This section of the form focuses on the viability of the application. This section asks the user to rate the usefulness of the application, the viability of the application, the realism of the application, and the potential of the application.

![Preview Viability](./img/Deliverable%202/testing/viability-form.png)

**Hypothesis**:

1. If we correctly implement the functionalities of the application, the user will perceive the application as useful.
2. If we correctly implement the functionalities of the application, the user perceive rate the application as viable for the Colombian market.

#### Esthetics Quality of the Application

This section of the form focuses on the esthetics quality of the application. This section asks the user to rate the esthetics quality of the application, the visual design of the application, the visual appeal of the application and the ux/ui design of the application.

![Preview Esthetics Quality of the Application](./img/Deliverable%202/testing/ux-form.png)

**Hypothesis**:

1. If we have a modern and clean design, the user will perceive the application as visually appealing.
2. If we have a modern and clean design, the user will perceive the application as having a good ux/ui design with a good contrast between the colors.
3. If we have a modern and clean design, the user will perceive the application as having a good visual design.
4. If we have a modern and clean design, the user will perceive the application was made for the purpose of searching IPSs.

#### Results

The results of the form were collected and analyzed by Juan Felipe Restrepo. The results were positive, with an average rating of 4.5 out of 5. The feedback was shared with the team to improve the application.

![Reported Results](./img/Deliverable%202//testing/results-form.png)

[Excel with Reported Results](https://eafit-my.sharepoint.com/:x:/g/personal/jfrestrepb_eafit_edu_co/EbvwxkvfZWxCuL-czpQOtP0B95DOUAm2Xka30Jr-Vwfg4w?e=cAC7AT)

[Summary of Reported Results](https://eafit-my.sharepoint.com/:b:/g/personal/jfrestrepb_eafit_edu_co/EcWHd3aqXuxGqaF3fBrATwkBDD1XpHGeGo5p9ikCqhmeQA?e=x0mrXp)

# Error Reporting 

For the error reporting, we used GitHub Projects where a view contains all the reported bugs and issues. The issues were reported by the team member who found the bug. The issues were assigned to the team member responsible for fixing the bug. The issues were prioritized by the team to fix the most critical bugs first. The issues were closed when the bug was fixed. The issues were shared with the team to improve the application. You can see filter the reported bugs for sprint 1, 2 or 3 by looking at the `iteration` label.

[Link to Error Reporting View](https://github.com/users/KevinQzG/projects/5/views/16)

For this sprint we had a total of 4 bugs reported.