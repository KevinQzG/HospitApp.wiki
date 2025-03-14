# Architectural Basis

## Table of Contents

- [1. Scope](#1-scope)
- [2. Components Description](#2-components-description)
- [3. Used Architectural Style](#3-architectural-patterns) 
    - [3.1. Application Type](#31-application-type)
    - [3.2. Architectural Style](#32-architectural-style)
    - [3.3. Programming Languages](#33-programming-languages)
    - [3.4. Technical Aspects](#34-technical-aspects)
    - [3.5. Frameworks](#35-frameworks)
- [4. Architectural Diagrams](#4-architectural-diagrams)
    - [4.1. Class Diagram](#41-class-diagram)
    - [4.2. Entity-Relationship Diagram](#42-entity-relationship-diagram)
    - [4.3. Architecture Diagram](#43-architecture-diagram)

## 1. Scope 

We define the scope of HospitApp as the set of functionalities that the application is expected to have. Below are the expected features of the application:  

1. *User Registration*: The application will allow users to register. To do this, the user will be asked for their first name, last name, email, and password.  
2. *Login*: The application will allow users to log in. Users will be required to enter their email and password. Additionally, administrators will be able to log in with their credentials.  
3. *Search with Filters for Specialty, Health Insurance, Range, and Sorting by Proximity, Rating, and Promotions*: Users will be able to search for hospitals and clinics based on specialty, health insurance provider, distance range, and sort results by proximity, rating, and promotions.  
4. *Redirection to Google Maps or Waze*: Users will be able to redirect to Google Maps or Waze to get directions to the selected hospital or clinic.  
5. *Review System*: Users will be able to rate and leave reviews for hospitals and clinics.  
6. *Promotion System*: Hospitals and clinics will be able to request to publish promotions, which will be approved by the administrator.  
7. *IPS and Review Management System*: The administrator will be able to manage healthcare providers (IPS) and delete user reviews that violate the application's policies.  
8. *Location Scope*: For now, the location limit is defined as the entire territory of Antioquia.  

### Future Scope  

- *Review Reporting System*: Users will be able to report reviews that violate the application's policies.  
- *Hospital and Clinic Login System*: Hospitals and clinics will be able to log in to manage their information.  
- *Automatic Hospital and Clinic Update System*: The application will automatically update hospital and clinic information through web scraping and integration with government databases.

## 2. Components Description

![C4 drawio](https://github.com/user-attachments/assets/8dcda19b-5d4d-4bff-9ea7-8bb4f52b79bc)

## 3. Used Architectural Style

3 layers architecture 

### 3.1. Application Type

Web app PWA

### 3.2. Architectural Style

3 layers 

### 3.3. Programming Languages

Type script
HTML - CSS 

### 3.4. Technical Aspects


1. *Variable Naming: Use **snake\_case* for all variables and function names, except for constants, which should be in *SCREAMING\_SNAKE\_CASE*.

   and for const shoud be like this \_CONST

   javascript
   const _API_URL = "https://api.example.com";
   const _MAX_RETRIES = 3;
   let user_session = getSession();
   

2. *Constants*: All constants must be declared in SCREAMING_SNAKE_CASE and should be stored in configuration files whenever possible.

   javascript
   export const DB_CONNECTION_STRING = "mongodb://localhost:27017/mydb";
   

3. *Componentization: It is recommended to **divide the UI into reusable components* inside the components/ folder.

   javascript
   import Button from "@/components/Button";
   

4. *Code and Comments in English: All code and comments must be written in **English* to ensure consistency and maintainability.

   javascript
   // Fetch user data from API

   

5. *Folder Structure*:

   - All folder names *must start in lowercase*.
   - Use a *layered structure* (components/, services/, utils/, pages/, etc.).


```bash
   plaintext
   ├── app/
        ├──folder/
	    ├──page
   ├── components/
   ├── services/
   ├── utils/
   ├── pages/
   ├── styles/
   ├── hooks/
   ├── pages/
        ├── api/
```

*Justification for Using ESLint*
   
We will use ESLint as a static code analyzer because we consider it a useful tool that is easy to implement yet robust enough for our project. It helps enforce coding standards, catch potential errors early, and improve overall code quality, making our development process more efficient and maintainable.


6. *Reusable Functions*:

   - Common methods like database connections should be placed in services/ or lib/.

   javascript
   import { db_connect } from "@/services/db";
   

7. *Organized Imports*:

   - Use absolute imports from the root (@/ instead of ../).
   - Avoid absolute imports for internal files.

   javascript
   import { db_connect } from "@/services/db";
   import { get_session } from "next-auth/react";

### 3.5. Frameworks

*Next Js*

![next](https://github.com/user-attachments/assets/37734782-d8f7-4628-883f-363ad1f1abff)

## 4. Architectural Diagrams

### 4.1. Class Diagram

![Model](https://www.mermaidchart.com/raw/d30a47d4-11fc-4d94-9902-a7782aabc3cb?theme=dark&version=v0.1&format=svg)


### 4.2. Entity-Relationship Diagram
![Untitled diagram-2025-02-24-180334](https://www.mermaidchart.com/raw/716b1c80-f9a0-49a3-b165-a29acf7c06a9?theme=dark&version=v0.1&format=svg)


### 4.3. Architecture Diagram
![Architecture drawio](https://github.com/user-attachments/assets/82b99918-81d1-4402-8510-b3a8531c86ae)
