# **Lab2 — Library System**

## **Use Cases**

* **UC1.** Sign up

* **UC2.** Sign up using email & password

* **UC3.** Sign up via Google

* **UC4.** Log in

* **UC5.** Log in using email & password

* **UC6.** Log in via Google

* **UC7.** Search books

* **UC8.** View book info

* **UC9.** View author info

* **UC10.** Loan book

* **UC11.** Return book

* **UC12.** View loan info

* **UC13.** Contact admin

* **UC14.** Get user support

* **UC15.** Admin log in using email and password

* **UC16.** Manage books (Admin)

* **UC17.** Manage loans (Admin)

* **UC19.** Support users (Admin)

---

## **Functional Requirements**

* **FR1.** System should allow a new user to register via email + password or Google
* **FR2.** System should allow a registered user to log in via email + password or Google
* **FR3.** System should allow user to search books
* **FR4.** System should allow user to view detailed book information
* **FR5.** System should allow user to view author information
* **FR6.** System should allow user to loan a book
* **FR7.** System should allow user to return a previously loaned book
* **FR8.** System should allow user to view loan status and loan history
* **FR9.** System should allow user to contact admin
* **FR10.** System should allow user to get support
* **FR11.** System should allow admin login via email + password
* **FR12.** System should allow admin to manage books (create/update/delete)
* **FR13.** System should allow admin to manage loans (view/update/close)
* **FR14.** System should allow admin to process user support requests
* **FR15.** System must implement RBAC (roles **USER**, **ADMIN**)

---

## **Non-Functional Requirements**

* The application architecture must allow horizontal scaling
* Passwords must be stored in encrypted form
* Access to users’ personal data must be restricted (privacy policy required)
* The UI must be intuitive and user-friendly
* System must support multi-language interface (initial: Ukrainian, English)
* System must support concurrent use by multiple users
* Average response time must not exceed 5 seconds under a load of 10,000 concurrent users
* Monthly downtime due to maintenance must not exceed 2 hours
* In case of system failure, all user and loan data must remain intact
* Full recovery after a system failure must occur within 1 hour

---

## **Traceability Matrix**

| **FR / UC**                  | UC1 | UC2 | UC3 |  UC4  |  UC5  |  UC6  | UC7 | UC8 | UC9 |  UC10 |  UC11 |  UC12 |  UC13 |  UC14 |  UC15 |  UC16 |  UC17 |       UC19      |
| ---------------------------- | :-: | :-: | :-: | :---: | :---: | :---: | :-: | :-: | :-: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :-------------: |
| **FR1 — Register new user**  |  ✅  |  ✅  |  ✅  |       |       |       |     |     |     | **✅** | **✅** | **✅** | **✅** | **✅** |       |       |       |                 |
| **FR2 — User login**         |     |     |     |   ✅   |   ✅   |   ✅   |     |     |     | **✅** | **✅** | **✅** | **✅** | **✅** |       |       |       |                 |
| **FR3 — Search books**       |     |     |     |       |       |       |  ✅  |     |     |       |       |       |       |       |       |       |       |                 |
| **FR4 — View book info**     |     |     |     |       |       |       |     |  ✅  |     |       |       |       |       |       |       |       |       |                 |
| **FR5 — View author info**   |     |     |     |       |       |       |     |     |  ✅  |       |       |       |       |       |       |       |       |                 |
| **FR6 — Loan book**          |     |     |     | **✅** | **✅** | **✅** |     |     |     | **✅** |       |       |       |       |       |       |       |                 |
| **FR7 — Return book**        |     |     |     | **✅** | **✅** | **✅** |     |     |     |       | **✅** |       |       |       |       |       |       |                 |
| **FR8 — View loan info**     |     |     |     | **✅** | **✅** | **✅** |     |     |     |       |       | **✅** |       |       |       |       |       |                 |
| **FR9 — Contact admin**      |     |     |     | **✅** | **✅** | **✅** |     |     |     |       |       |       | **✅** |       |       |       |       |                 |
| **FR10 — Get support**       |     |     |     | **✅** | **✅** | **✅** |     |     |     |       |       |       |       | **✅** |       |       |       | **(via admin)** |
| **FR11 — Admin login**       |     |     |     |       |       |       |     |     |     |       |       |       |       |       | **✅** | **✅** | **✅** |      **✅**      |
| **FR12 — Manage books**      |     |     |     |       |       |       |     |     |     |       |       |       |       |       |       | **✅** |       |                 |
| **FR13 — Manage loans**      |     |     |     |       |       |       |     |     |     |       |       |       |       |       |       |       | **✅** |                 |
| **FR14 — Process support**   |     |     |     |       |       |       |     |     |     |       |       |       |       |       |       |       |       |      **✅**      |
| **FR15 — RBAC (USER/ADMIN)** |  ✅  |  ✅  |  ✅  |   ✅   |   ✅   |   ✅   |     |     |     |   ✅   |   ✅   |   ✅   |   ✅   |   ✅   |   ✅   |   ✅   |   ✅   |        ✅        |
