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

#### IPS Manager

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

#### Patient 

1. **Filter and Sort Hospitals**: The patient will use the platform to search for hospitals based on their medical needs, insurance coverage, and location. While filtering or after filtering the patient can sort the hospitals by rating, distance, or promotion.
2. **Select Hospital**: The patient will select a hospital from the list of hospitals that meet their criteria.
3. **View Hospital Reviews**: The patient will view the reviews left by other patients on the platform to make an informed decision.
4. **Navigate to Hospital**: The patient will use the platform to navigate to the selected hospital using Google Maps or Waze.
5. **Sign Up or Log in**: The patient will sign up or log in to the platform to be able to rate its service after visiting the hospital.
6. **Rate Hospital**: After visiting the hospital, the patient will be able to rate the service received at the hospital by leaving a review on the platform.
7. **Edit or Delete Review**: The patient will be able to edit or delete the review left on the platform after visiting the hospital.

#### IPS Manager

1. **Register Hospital**: The hospital owner will use the platform to register their hospital, providing information such as the hospital's name, address, specialisms, and insurance coverage through a form which will be reviewed by the platform's administrators.
2. **Send Promotion**: The hospital owner will use the platform to promote their hospital by sending a form to the platform's administrators. 

#### Administrator

1. **Log in**: The administrator will log in to the platform to access the administrator functionalities.
2. **Manage Hospitals**: The administrator will use the platform to create, edit, remove and watch the platforms's hospitals or IPSs.
3. **Promote Hospitals**: The administrator will manage the promotions sent by the hospital owners.
4. **Manage Reviews**: The administrator will be able to view the reviews left by patients on the platform to delete them if necessary.

#### Use Cases Diagram
![Use Cases Diagram Image](./img/Deliverable%200/Product%20Definition/Use%20Cases%20Diagram%20HospitApp%20P2.jpg)
*[Interact with HospitApp's Use Cases Diagram](https://miro.com/app/board/uXjVLjWqotc=/?share_link_id=894732702580)*

### 1.5 Terms Glossary

| Term | Definition |
|------------------|------------------|
| **HospitApp** | A web-based platform that allows users to search for hospitals based on their medical needs, insurance coverage, and location. It also provides real-time navigation to the selected hospital using Google Maps or Waze. |
| **Patient** | A person who needs medical attention, who may or may not know the healthcare system. This person may be facing an emergency or looking for a specific medical service or hospital that accepts their insurance. |
| **IPS Manager** | A person who owns a hospital and wants to be listed on the platform to attract more patients. |
| **Administrator** | A person who manages the platform and ensures that the information provided by the hospital owners is accurate and up-to-date. |
| **IPS** | Institución Prestadora de Servicios de Salud, a healthcare provider institution such as a hospital. |
| **EPS** | Entidad Promotora de Salud, a healthcare provider institution such as a health insurance company. |
| **Specialisms** | The specializations or medical services offered by a IPS. |
| **Backend** | The server-side of the platform, which is responsible for managing the database and ensuring that the platform is always available and responsive. |
| **Frontend** | The client-side of the platform, which is responsible for displaying the information to the user and handling the user's interactions. |
| **UX-UI** | User Experience and User Interface, the design and functionality of the platform that allows the user to interact with it. |
| **Scrum Master** | A person who ensures that the Scrum team follows the Scrum process and helps the team to be more effective. |
| **Tester** | A person who tests the platform to ensure that it works as expected and that there are no bugs or errors. |
| **Architect** | A person who designs the platform's architecture, ensuring that it is scalable, secure, and efficient. |
| **Programmer** | A person who writes the code for the platform, ensuring that it works as expected and that it meets the requirements. |
| **Product Owner** | A person who is responsible for the product and ensures that it meets the needs of the users and the stakeholders. |
| **Backlog** | A list of all the tasks that need to be done to complete the platform. |
| **Sprint** | A time-boxed period during which a specific set of tasks must be completed. |
| **User Story** | A description of a feature or functionality of the platform from the perspective of the user. |
| **Prototype** | A model or mockup of the platform that allows the stakeholders to see how it will look and work. |
| **Mockup** | A visual representation of the platform that shows the layout, design, and functionality. |
| **User Story Mapping** | A technique that helps to organize and prioritize the user stories of the platform. |
| **API** | Application Programming Interface,git a set of rules and protocols that allow different software applications to communicate with each other. |
| **Database** | A collection of data that is organized so that it can be easily accessed, managed, and updated. |
| **SQL** | Structured Query Language, a programming language used to manage and manipulate relational databases. |
| **NO-SQL** | Not Only SQL, a type of database that provides a mechanism for storage and retrieval of data that is modeled in means other than the tabular relations used in relational databases. |
| **PostgreSQL** | An open-source relational database management system emphasizing extensibility and SQL compliance. |
| **MongoDB** | A cross-platform document-oriented database program, classified as a NoSQL database program. |
| **Framework** | A platform for developing software applications that provides a foundation on which software developers can easily build programs for a specific platform. |
| **Client** | A computer program or device that requests services or resources from a server. |
| **Server** | A computer program or device that provides functionality for other programs or devices, called "clients". |
| **Web Browser** | A software application used to access information on the World Wide Web. |
| **User Devices** | Any device such as phones, tablets, desktop, laptops, etc., with an internet connection. |
| **Web Application** | A software application that runs on a web server and needs a web browser to be accessed, unlike computer-based software programs that are stored locally on the Operating System (OS) of the device. |
| **Next.js** | A React framework that allows the platform to be server-side rendered and provide a better user experience. |
| **Vercel** | A cloud platform for static sites and Serverless Functions that fits perfectly with the platform's architecture. |
| **JavaScript** | A programming language that conforms to the ECMAScript specification. |
| **TypeScript** | A programming language that is a strict syntactical superset of JavaScript and adds optional static typing to the language. |
| **React** | A JavaScript library for building user interfaces. |
| **Node.js** | A JavaScript runtime built on Chrome's V8 JavaScript engine. |
| **CSS** | Cascading Style Sheets, a style sheet language used for describing the presentation of a document written in a markup language like HTML. |
| **HTML** | Hypertext Markup Language, the standard markup language for documents designed to be displayed in a web browser. |
| **Cloud Service** | A service that provides cloud computing resources and services over the internet. |
| **Google Maps API** | Application which allows the platform to guide the user to the selected hospital using Google Maps. |
| **Waze API** | Application which allows the platform to guide the user to the selected hospital using Waze. |


## 2. Needs Determination

### 2.1. Communication Techniques

We mainly used 2 techniques to communicate with among the team members, the stakeholders and gather the requirements for the platform:

1. **Interviews**: We conducted interviews mainly virtual with the stakeholder to gather information about the health system, getting our requirements approved and feedback on the platform's design and functionalities. 
2. **Meetings**: We held meetings with the team members to discuss the platform's architecture, design, functionalities, work distribution and progress on the first delivery. These meetings helped us to align our vision and ensure that we were all on the same page. They were face-to-face meetings and virtual meetings. 

The meetings information was stored in the [Meeting Page](./Meetings.md) of the Wiki. 

### 2.2. Exploration of Records and Similar Applications

| Similar Application | URL | Screen | Difference Factor | 
|------------------|------------------|---------|---------|
| **ArcGIS** | [ArcGIS](https://www.arcgis.com/apps/mapviewer/index.html?webmap=392a8a8ae29c4d8083f1e963b3141493) | ![Web Page ArcGIS Image](./img/Deliverable%200/Product%20Definition/Argis.png) | This web page allows user to watch all the existing laboratories, drugstores and hospitals from Colombia. Nevertheless, it doesn't show what services the hospitals offer, which EPSs cover a hospital and it's not very user-friendly. Besides, it doesn't even give you indications to get to the selected hospital. |
| **HolaDoctor** | [HolaDoctor](https://holadoctor.com/) | ![Web Page HolaDoctor Image](./img/Deliverable%200/Product%20Definition/HolaDoctor.png) | This web application offers medical or health advice to users. In addition, it tells people what to do with various medical problems or conditions. However, it does not help you find a hospital where you can be treated according to your EPS, nor does it help you get to the desired hospital. It is simply an informative application about health.|
| **Doctoralia** | [HolaDoctor](https://www.doctoralia.co/) | ![Web Page Doctoralia Image](./img/Deliverable%200/Product%20Definition/Doctoralia.png) | This web application filters physicians by their need (Specialty, Diseases, Services, etc.) and the city where you need the treatment. Although this application has information about the hospital, its information is not 100% accurate. Many of their specialties and EPSs do not match with the actual information of a hospital. Besides, Doctoralia seeks to connect health professionals with patients, while we seek to ease access to hospitals based on people's needs and insurances. |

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

![HospitApp Main Page Image](./img/Deliverable%200/Product%20Definition/HospitApp%20Main%20Page.png)
*[Play Mode Prototype Link](https://www.figma.com/proto/X2bLzUH06g083rj9HzJVED/HospitAPP?node-id=1-220&p=f&t=Y1TPCuM7GgPPHvyn-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A220)*

*[Editor Mode Prototype Link](https://www.figma.com/design/X2bLzUH06g083rj9HzJVED/HospitAPP?node-id=1057-59&t=KYonrZpPWNcwPk2z-1)*


## 6. Prototype Acceptation Tests

The evidence of the client's approval of the prototype can be found in the [Pruebas de Aceptación de Prototipo](https://github.com/KevinQzG/HospitApp/blob/main/docs/Pruebas%20de%20Aceptacio%CC%81n%20de%20Prototipo.xlsx) file.

| User Story ID or Functional Requirement - Acceptance Criteria | Scene | Test Steps | Expected Result | Actual Result | Pass/Fail | Comments |
|------------------|------------------|---------|---------|---------|---------|---------|
| **FR01-04** | When the search button is clicked, the system must display all IPSs that match the selected filters. | 1. Go to the main page<br>2. Click on the search button<br>3. The prototype should display hospitals | The system must display a list of hospitals after clicking the search button | The expected result was successfully obtained. | Passed | It would be highly recommended that when you show me the list of IPS of my search allows me to see the data in MapGis type, so it shows graphically the points of location of these health providers.<br>For example, when you search for Casa en Finca raiz you can see it in the list and see it located on the map. |
| **FR02-03** | When a sort option is selected or changed (ascending/descending), the system must immediately update and display the IPSs list in the specified order. | 1. Go to the main page<br>2. Click on the search button<br>3. The prototype should display hospitals | The system must display a sorted list of hospitals after the search button is clicked. | The expected result was successfully obtained. | Passed | No comments |
| **FR03-01** | When an IPS is clicked in the IPSs list, the system must display all the information about the selected IPS. | 1. Go to the main page<br>2. Click on the search button<br>3. Click on the "Más Información" button on the "Hospital San Vicente" item of the list. | The system must display all the information and reviews of "Hospital San Vicente". | The expected result was successfully obtained. | Passed | It would be highly recommended and profitable to show an image of the entity, which is transmitted to the end customer if it has quality infrastructure. Since in the previews all have the same logo and I do not see the differential approach from the web marketing is more attractive to get an idea of the IPS.<br>Possible solution:<br>1.see if when the ips registers store a photo which would change the data structure by adding a data type “image” to your DB.<br>2. see if it is possible with the address to connect some google service that will bring me the photo from maps. “Validate if it is possible and does not infect CopyRight”. |
| **FR04-01** | The system must allow me to create a review for an IPS, including a rating (e.g., 1-5 stars) and an optional text comment. | 1. Go to the main page<br>2. Click on the search button<br>3. Click on the "Más Información" button on the "Hospital San Vicente" item of the list.<br>4. CLick on the "Escribe una Reseña" button | The system must display 2 views to create reviews and a successfull message when a review is submitted | The expected result was successfully obtained. | Passed | No comments |
| **FR05-01** | The system must allow me to register a new account. | 1. Go to the main page<br>2. Click on the "Iniciar Sesión" button<br>3. Click on the "Iniciar Sesión" button<br> | The system must display a window with the profile information | The expected result was successfully obtained. | Passed | No comments |
| **FR05-07** | The system must allow me to log in using my registered email address and password. | 1. Go to the main page<br>2. Click on the "Iniciar Sesión" button<br>3. Click on the "Crear Cuenta" button<br>4. Click on the "Confirmar Datos" button<br> | The system must have display a sign up window and return to the main page. | The expected result was successfully obtained. | Passed | No comments |
| **FR05-12** |  The system must allow me to log out from my account securely | 1. Go to the main page<br>2. Click on the "Iniciar Sesión" button<br>3. Click on the "Iniciar Sesión" button<br>4. Click on the "Door Out Icon" button<br> | The system must get out of the profile window and return to the main page to log in again. | The expected result was successfully obtained. | Passed | No comments |
| **FR06-01** | The system must ensure the following fields are included in the form. | 1. Go to the main page<br>2. Click on the search button<br>3. Click on the "Ir Al Formulario de Solicitud" button. | The system must display a form to submit with the information of an IPS which doesn't currently exist in HospitApp. | The expected result was successfully obtained. | Passed | No comments |
| **FR07-02** | The system must display a promotion request form. | 1. Go to the main page<br>2. Click on the search button<br>3. Click on the "Solicitar Patrocinio" button. | The system must display a form to submit with the information of an IPS to request a promotion. | The expected result was successfully obtained. | Passed | No comments |
| **FR08-01** | The system must display a button for Waze and Google Maps in the selected IPS details page. | 1. Go to the main page<br>2. Click on the search button<br>3. Click the "Más Información" button on the "Hospital San Vicente" item of the list.<br> | The system must display 2 buttons to redirect to Waze and Maps. | The expected result was successfully obtained. | Passed | No comments |
| **FR09-01** | The system must provide an option in the IPS list to select the promotion rank. | 1. Go to the main page<br>2. Click on the "Iniciar Sesión" button<br>3. Click on the "Google" button<br>4. Click on the "Hospital San Vicente" name. | The system must display the information about the San Vicente Hospital with a section to promote this hospital | The expected result was successfully obtained. | Passed | Keep in mind that if it is an IPS and want to pay to promote I must tell the customer the means of payment and if it is virtual should have a gateway that has costs of use to process the payment or indicate a business account to make consignment. <br>Evaluate if the client pays, wants to promote it immediately, only weekends or a specific range of dates, think what are the commercial plans I am offering for this promotion in HospiApp. |
| **FR10-01** | The system must redirect the administrator to the admin page upon successful login. | 1. Go to the main page<br>2. Click on the "Iniciar Sesión" button<br>3. Click on the "Google" button<br> | The system must display a list of existing IPSs. Which is the main page of the administrator. | The expected result was successfully obtained. | Passed | No comments |
| **FR11-01** | The system must allow the administrator to view a list of all IPSs. | 1. Go to the main page<br>2. Click on the "Iniciar Sesión" button<br>3. Click on the "Google" button<br>4. Click on the "Hospital San Vicente" name.  | The system must display a button to create new ones in the main admin page and buttons to delete, edit and promote in the San Vicente Hospital View | The expected result was successfully obtained. | Passed | No comments |
| **FR12-01** | The system must allow the administrator to delete a review from the list. | 1. Go to the main page<br>2. Click on the "Iniciar Sesión" button<br>3. Click on the "Google" button<br>4. Click on the "Hospital San Vicente" name. | The system must display a list of all the existing reviews for the selected IPS with the following items: rate, comment, IPS and delete button | The expected result was successfully obtained. | Passed | No comments |