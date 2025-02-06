>**Languages:** [English](1-Product-Definition) | [Español](1-Definicion-Producto)

# Product Definition

## Table of Contents

- [1. Project Generalities](#1-project-generalities)
  - [1.1 Problem Description and Solution (Software)](#11-problem-description-and-solution-software)
  - [1.2 People and Project Roles](#12-people-and-project-roles)
  - [1.3 Target Audience and Context](#13-target-audience-and-context)
  - [1.4 Description of the Interaction Process](#14-description-of-the-interaction-process)
  - [1.5 Terms Glossary](#15-terms-glossary)
- [2. Needs Determination](#2-needs-determination)
  - [2.1. Communication Techniques](#21-communication-techniques)
  - [2.2. Exploration of Records and Similar Applications](#22-exploration-of-records-and-similar-applications)
- [3. Product's User Story Mapping and Backlog](#3-product-s-user-story-mapping-and-backlog)
  - [3.1 User Story Mapping](#31-user-story-mapping)
  - [3.2 Backlog](#32-backlog)
- [4. Sprint Backlog](#4-sprint-backlog)
- [5. Prototypes/Mockups](#5-prototypes-mockups)

## 1. Project Generalities

### 1.1 Problem Description and Solution (Software)

#### Problem Statement  

In Colombia, accessing healthcare services **efficiently and quickly** is a challenge for many people, especially:
- Those facing **emergencies**.
- Individuals unfamiliar with the **healthcare system**.
- Patients with **specific insurance coverage** restrictions.
- **Travelers and international students** looking for hospitals that accept their insurance.

The **lack of integration** with navigation tools makes reaching medical centers **slower and more complex**, leading to:
- **Delays in medical attention**.
- **Uncertainty** about which hospitals accept specific insurance plans.
- **Barriers to equitable access** to healthcare.

#### Solution: HospitApp  

HospitApp offers **a smart, user-friendly, and real-time solution** that allows users to **quickly locate** the most suitable hospitals and navigate to them effortlessly. It¿s a **web-based platform** that allows users to search for hospitals based on their medical needs, insurance coverage, and location. It also provides real-time navigation to the selected hospital using Google Maps or Waze.

### 1.2 People and Project Roles

| Name              | Role               | Contact |
|------------------|------------------|---------|
| **Luis Carlos Castro**     | [Product Owner]        | [Email](mailto:luiscarlos3007@hotmail.com) |
| **Kevin Quiroz**     | [Programmer/UX-UI Designer]        | [GitHub](https://github.com/KevinQzG)  |
| **Juan Felipe Restrepo**     | [Scrum Master/Tester]        | [GitHub](https://github.com/JuanFelipeRestrepoBuitrago) |
| **Julián Mejía**     | [Architect/Programmer]| [GitHub](https://github.com/Julimejia) |

### 1.3 Target Audience and Context

#### Patient 

- **Description**: A person who needs medical attention, who may or may not know the healthcare system. This person may be facing an emergency or looking for a specific medical service or hospital that accepts their insurance.
- **System Interaction**: The patient will use the platform to search for hospitals based on their medical needs, insurance coverage, and location. They will also use the platform to navigate to the selected hospital using Google Maps or Waze. And they will be able to rate the service received at the hospital by leaving a review on the platform after their visit and their login.

#### Hospital Owner

- **Description**: A person who owns a hospital and wants to be listed on the platform to attract more patients.
- **System Interaction**: The hospital owner will use the platform to register their hospital, providing information such as the hospital's name, address, specialisms, and insurance coverage through a form which will be reviewed by the platform's administrators. The hospital owner will also be able to view the reviews left by patients on the platform. Lastly, the hospital owner will be able to promote their hospital by sending a form to the platform's administrators.

#### Administrator

- **Description**: A person who manages the platform and ensures that the information provided by the hospital owners is accurate and up-to-date.
- **System Interaction**: The administrator will use the platform to create, edit, remove and watch the platforms's hospitals or IPSs. The administrator will also be able to view the reviews left by patients on the platform to delete them if necessary and manage the promotions sent by the hospital owners. All the functionalities of the administrator will be available after logging in as an administrator.

#### Context

##### Fronted (Client)

- **Web Browser (Software)**: The platform will be accessible through a web browser.
- **User Devices (Hardware)**: The platform will be accessible on any device such as phones, tablets, desktop, laptops, etc., with an internet connection.

##### Backend (Server)

- **Database (Software)**: The platform's database will store information about the hospitals, specialisms, insurance coverage, reviews, and promotions. This database will be managed by the platform's administrators to ensure that the information provided by the hospital owners is accurate and up-to-date, it is an application which let the administrators to manage the platform's data. NO-SQL databases will be used to store the data.
- **Framework (Software)**: The platform will be built using Next.js, a React framework, which will allow the platform to be server-side rendered and provide a better user experience.
- **Database Server (Hardware)**: The database server will be hosted on a cloud service like MongoDB Atlas which has its own physical servers.
- **Server (Hardware)**: The platform will be hosted on a server that will handle the requests made by the users and the administrators. The server will be responsible for managing the database and ensuring that the platform is always available and responsive. The server will be hosted on a cloud service like Vercel. Vercel has its own physical servers.

##### External Services

- **Google Maps API**: Used to provide real-time navigation to the selected hospital.
- **Waze API**: Used to provide real-time navigation to the selected hospital.
- **EPS Services Database API**: Used to provide updated data on the hospitals' insurance coverage to maintain the platform's database up-to-date. This API will be used just in case an API like this exists.

#### Context Diagram

![Context Diagram Image](./img/Deliverable%200/Product%20Definition/Context%20Diagram%20HospitApp%20P2.jpg)
*[Interact with HospitApp's Context Diagram](https://miro.com/app/board/uXjVLjvi4eU=/?share_link_id=636778258969)*

### 1.4 Description of the Interaction Process 

![Use Cases Diagram Image](./img/Deliverable%200/Product%20Definition/Use%20Cases%20Diagram%20HospitApp%20P2.jpg)
*[Interact with HospitApp's Use Cases Diagram](https://miro.com/app/board/uXjVLjWqotc=/?share_link_id=894732702580)*

### 1.5 Terms Glossary

## 2. Needs Determination

### 2.1. Communication Techniques

### 2.2. Exploration of Records and Similar Applications

## 3. Product's User Story Mapping and Backlog

### 3.1 User Story Mapping

![User Story Mapping Image](./img/Deliverable%200/Product%20Definition/User%20Story%20Mapping.jpg)

*[View the interactive User Story Mapping on Miro](https://miro.com/app/board/uXjVLmZ0PQA=/?share_link_id=173303742601)*

### 3.2 Backlog

![Backlog Image](./img/Deliverable%200/Product%20Definition/Backlog.png)

*[Interact with HospitApp's Backlog](https://github.com/users/KevinQzG/projects/5/views/8)*

## 4. Sprint Backlog

![Sprint Backlog #1](./img/Deliverable%200/Product%20Definition/Sprint%201.png)
*[Interact with HospitApp's Sprint Backlog #1](https://github.com/users/KevinQzG/projects/5/views/10)*

## 5. Prototypes/Mockups

## 6. Prototype Acceptation Tests

| User Story ID or Functional Requirement - Acceptance Criteria | Scene | Test Steps | Expected Result | Actual Result | Pass/Fail | Comments |
|------------------|------------------|---------|---------|---------|---------|---------|
| **FR01-01** | The system must allow me to select multiple specialisms from the available options in the specialisms filter field. | 1. Go to the main page<br>2. Click on the specialisms filter field<br>3. Select multiple specialisms | The system must allow me to select multiple specialisms from the available options in the specialisms filter field. | Client | Pass/Fail | Comments |