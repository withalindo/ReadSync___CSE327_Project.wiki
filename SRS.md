# Software Requirements Specification for Library Management System

---

### Prepared by:

1. Hasnat Karibul Islam (2211275042)  
2. Karma Sonam Rabgay (2233716042)  
3. Raqibul Hasan (2022473642)  
4. Anisha Ashfiya Alamgir (2211044642)

### Submitted to:  
**Dr. Md Musfique Anwar**  
**North South University**  
**Software Engineering (CSE327)**  
**February 25, 2025**

---

## Revision History

| Revision | Date       | Author(s)             | Description     |
|:--------:|:----------:|:---------------------:|-----------------|
| 1.0      | 25-02-2025 | Hasnat Karibul Islam  | Initial Draft   |
| 1.1      | 02-03-2025 | Hasnat Karibul Islam  | Minor Revisions |
| 2.0      | 09-04-2025 | Hasnat Karibul Islam  | Major Revisions |

---

# Chapter 1: Introduction

## 1.1 Purpose

The purpose of this document is to define the requirements for the development of a Library Management System (LMS). The system will automate and streamline library operations, including book inventory management, member registration, book borrowing and return, and report generation. This document will guide developers, testers, and stakeholders to ensure the system meets the desired functionality and performance levels.

## 1.2 Intended Audience

- Developers  
- Testers  
- Project Manager

## 1.3 Intended Use

- **Developers:** Can use this SRS to understand the project scope, prioritize features, and identify areas for future improvements or upgrades.  
- **Testers:** Can utilize this SRS to structure the testing process efficiently and focus on critical functionalities and error-prone areas.  
- **Project Manager:** Will use this document to oversee the development process, manage timelines, and ensure that the deliverables meet business goals.

## 1.4 Project Scope

The Library Management System is designed to simplify and enhance library operations for librarians, members, and administrators. This is a new system built from scratch that will efficiently manage books, members, and transactions. The system will address common challenges in libraries and provide seamless user services.

The system will:

1. Enable librarians to add, update, and delete book records.  
2. Allow members to search for books, check availability, and borrow/return books online.  
3. Offer remote access to library resources.  
4. Support report generation for book inventory and borrowing history.

### Objectives:

- To provide access to library resources and enhance user experience.  
- To simplify library operations and reduce manual workload.

### Goals:

- Ensure efficient management of library resources.  
- Provide a seamless experience for members to borrow and return books.

## 1.5 Risk Definition

- **System failure** may result in data loss or service disruption.  
- **Unauthorized access** may lead to data breaches.  
- **Performance issues** could create a negative user experience.

---

# Chapter 2: Overall Description

We are going to build a web-based Library Management System to simplify library activities for librarians, members, and administrators. The system will include book and member management by librarians, searching, borrowing, and returning of books by users, and report generation features. It will be a new product developed from the ground up to bring efficiency and simplicity to library resource management.

## 2.1 User Classes and Characteristics

This system targets two main user groups:

- **Admins:** Admins who manage the library’s operations.
- **Users:** General users who borrow books and access their accounts.

The system will be designed to be user-friendly and accessible to all users with basic computer knowledge.

## 2.2 User Needs

- **Admins:** Need to manage book records, track transactions, and generate reports and Need to manage user roles, monitor system health, and ensure 
    proper functionality.  
- **Users:** Need to search, borrow, and return books easily, and receive overdue notifications.  

## 2.3 Operating Environment

- **Operating System:** Windows, macOS, Linux  
- **Database:** MySQL  
- **Front-end:** HTML, CSS, JavaScript  
- **Back-end:** PHP

## 2.4 Constraints

- The system must run across all standard operating systems.  
- The project must be completed by **April 10, 2025**.

## 2.5 Assumptions

- Users can read and understand English.  
- Users have internet-enabled devices.  
- Users are familiar with basic web browsing.  
- Librarians have basic computer skills.

---

# Chapter 3: Requirements

## 3.1 Functional Requirements

1. **As a User/ admin,**  
   I want to login securely  
   **so that,** I can access my account and perform authorized actions.

   ### Confirmation:
   - The system will provide different login pages for admin and users where they can enter their credentials (email and password or admin Id and password).
   - The system will validate the credentials and grant access based on the user’s role (admin or user).

2. **As an admin,**  
   I want to add new books to keep the library inventory  
   **So that,** I can keep the library inventory up to date.

   **Confirmation**
   - The system will allow the librarian to add new books with an unique ISBN number.
   - Books will be added to the system after checking the state and ISBN number of the book.

3. **As an admin,**  
   I want to see the books name that was being requested by the user  
   **so that,** I can add that requested books.

   **Confirmation**
   - The system will show the requested book title to the admin.
   - Admins can see the book names that was being requested by the users.

4. **As an admin,**  
   I want an update panel where all the update functionalities,  
   **so that,** I can maintain the library accurately. 

   **Confirmation:**
   - The admins can access the update panel from the admin dashboard to maintain the library properly. 

5. **As an admin,**  
   I want to update the Books title if required,  
   **so that,** I can maintain the library properly.  

   **Confirmation:**
   - The admins can update the books title after discussing with their hierarchy to maintain the library stock and library properly.

6. **As an admin,**  
   I want to adjust the number of book copies if required,  
   **so that,** I can maintain the library properly.  

   **Confirmation:**
   - The admins can update the number of book copies after discussing with their hierarchy to maintain the library stock and library properly.

7. **As an admin,**  
   I want to adjust the book price if required,  
   **so that,** I can maintain the library properly.  

   **Confirmation:**
   - The admins can update the books price after discussing with their hierarchy to maintain the library properly

8. **As an admin,**  
   I want to manage book categories and genres  
   **so that,** I can organize the library’s collection effectively. 

   **Confirmation:**
   - The system will allow librarians to add, update, or delete book categories.
   - Books can be assigned to one or more categories during addition or editing.

9. **As a user,**  
   I want Register myself  
   **so that,** I can be a member of this library management system.

   **Confirmation:**
   - The system will allow users to register themselves.

10. **As a user,**  
    I want to make a request for a book  
    **so that,** I can get my desired books.

    **Confirmation:**
    - The system will allow users to make requests for books.

11. **As a user,**  
    I want to Borrow books from the library  
    **So that,** I can get books.

    **Confirmation:**
    - The system will allow the users to borrow books from the library management system.
    - Users can borrow books from the system’s **Borrow A Book** section.

12. **As a user,**  
    I want to see the books that I have borrowed from the library  
    **So that,** I KNOW which books I have to return

    **Confirmation:**
    - The system will display the books that the user has borrowed.
    - The system will display the borrowed books result in the "Borrowed Books" section.

13. **As a user,**  
    I want to return a book  
    **so that,** I can avoid overdue fines.

    **Confirmation:**
    - The system will allow members to return books and update the availability status.
    - If the book is returned late, the system will calculate and display the overdue fine.
    - The system will send a confirmation message for the return.

## 3.2 Non-functional Requirements

### Performance Requirements:

- The system must handle a high number of users without failure.  
- Responses should be returned within 5 seconds for any interaction.

### Security Requirements:

- The system will use a secure database with authentication and role-based access.  
- Members will have limited access (searching, borrowing), while admins will have full CRUD privileges.

### Safety Requirements:

- The system must not cause any physical harm or safety risk to its users.

---

# Chapter 4: Appendix A

## 4.1 Glossary

- **SRS (Software Requirements Specification):**  
    A Software Requirements Specification (SRS) is a detailed document that describes the functionality, performance, and constraints of a software 
    system to be developed. It includes both functional requirements (what the system should do) and non-functional requirements. The SRS serves as a blueprint for developers, testers, and stakeholders to ensure the system meets its intended goals.

- **LMS (Library Management System):**  
    A Library Management System (LMS) is a software designed to make library operations easier, such as book inventory management, member registration, 
    borrowing and returning of books, and report generation. It provides a platform for librarians, members, and administrators to manage library 
    resources efficiently.

- **ISBN (International Standard Book Number):**  
    A globally recognized unique identifier for books, used in inventory and cataloguing systems.

---



[Software_Requirements_Specification_Group_09.pdf](https://github.com/user-attachments/files/19760640/Software_Requirements_Specification_Group_09.pdf)