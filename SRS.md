# BIT Digital Clearance System

## Software Requirements Specification (SRS)

**Version:** 0.3  
**Status:** Draft for review  
**Date:** 4 December 2026  
**Prepared by:** Project developer

---

## 1. About this document

This document describes the planned BIT Digital Clearance System. It is based on the university's existing paper clearance process, the Reg. 13 Regular Student Clearance Sheet, and information gathered during project research.

The document is still a draft. Confirmed information is recorded as requirements, while details that still need to be checked with the university are clearly marked.

### 1.1 Purpose

The purpose of the system is to support the student clearance process at Bahir Dar Institute of Technology (BiT). It will help manage clearance requests, record decisions made by the responsible offices, and make it easier to follow a student's clearance progress.

The system is intended to support the existing process. It does not assume that the university has approved a fully paperless process or electronic signatures.

### 1.2 Project scope

The first version is intended for BiT students in their **second year and above**.

The system will cover:

- Student clearance requests and their progress.
- Clearance decisions from the relevant offices.
- Staff accounts and office-based permissions.
- Registrar review and final sign-off.
- Clearance records and basic record searching.

The Freshman Coordinator section on the original paper form is outside this project's scope.

### 1.3 Terms used

- **Reg. 13:** The form number printed on the university's Regular Student Clearance Sheet. It is the reference paper form, not an SRS section or a regulation number.
- **Clearance office:** An office that checks a student's clearance and records its decision.
- **Staff member:** A person authorized to process clearance for an assigned office.
- **Clearance action:** A decision or action recorded by an authorized staff member.

---

## 2. Existing clearance process

The current process is based on a physical clearance form.

1. The student gets a blank form from the Registrar.
2. The student fills in the relevant personal and academic details.
3. The student obtains the required signatures from the relevant offices and the academic advisor.
4. The student returns the completed form to the Registrar.
5. The Registrar checks the required signatures and signs the form.
6. Two copies are made: one for the student and one for the Registrar.
7. The Registrar keeps its copy as a physical record.

The exact order in which students visit the different offices has not been confirmed. The system should not require a fixed office-visit order unless the university confirms one.

### 2.1 Offices involved

| Office                  | Confirmed responsibility                                                                                                                                                     |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Library                 | Checks whether the student has returned borrowed books.                                                                                                                      |
| Housing Office          | Checks that dormitory materials are present as they were initially given to the student.                                                                                     |
| Student Café Service    | Handles clearance for regular café users.                                                                                                                                    |
| Students Service Center | Handles clearance for students who are not regular café users.                                                                                                               |
| Registrar               | Provides the blank form, receives the completed form, checks required signatures, signs off, and retains a copy.                                                             |
| Academic Advisor        | The student still obtains the advisor's signature. The paper form refers to the advisor's reason for approval when the clearance reason is not the end of the academic year. |

All students in the project scope need Library and Housing clearance.

### 2.2 Café clearance paths

There are two alternative paths:

- Regular café users go to **Student Café Service**.
- Students who are not regular café users go to the **Students Service Center**.

A student follows the applicable path, not both.

### 2.3 Information on the paper form

The existing form includes:

- Academic year and semester.
- Student name, father's name, and grandfather's name.
- Sex, faculty, department, and year of study.
- Student ID number.
- Reason for clearance.
- Student application date and signature.
- Academic advisor section.
- Clearance sign-off sections for the Library, Student's Café, Housing Office, and Registrar.
- Date the Registrar receives the clearance, including the ID card if necessary.

The listed reasons include:

- End of academic year.
- Disciplinary case.
- Withdrawal due to health or family problems.
- Academic dismissal.
- Complete dismissal.
- Other reason (to be specified).

The digital system should capture the relevant information, but the final fields and validation rules should be checked against the university's current requirements before implementation.

---

## 3. Users and permissions

The expected user groups are:

- **Students:** Submit and follow their own clearance requests.
- **Office staff:** Process clearance actions for their assigned office.
- **Registrar staff:** Review completed requests and record the final Registrar sign-off.
- **System administrator:** Manage accounts and office assignments.

The exact staff titles and administrative roles still need confirmation. These descriptions refer to system permissions, not necessarily official job titles.

### 3.1 Staff account rules

The following rules were established during project research:

- An office may have more than one authorized staff member.
- Each staff member uses an individual account; staff should not share accounts.
- A staff member can process clearance only for the office they are currently assigned to.
- For example, a Library staff member cannot approve Housing clearance.
- An administrator should be able to deactivate an account when a staff member leaves or is transferred.
- An administrator should be able to change a staff member's office assignment.
- Deactivating an account or changing an assignment must not erase that person's previous clearance actions.
- A deactivated account must not be able to perform new clearance actions.
- Each recorded action must identify the staff member who performed it and when it happened.
- Historical actions should preserve the office assignment that applied when the action was made.

The system should keep enough assignment history to explain past actions, rather than simply overwriting an employee's previous office.

---

## 4. Functional requirements

The system should provide the following functions.

### 4.1 Student and clearance request

- **FR-01:** The system should allow an eligible student to access their own clearance information.
- **FR-02:** The system should allow a student to start a clearance request.
- **FR-03:** The system should record the student's relevant personal and academic details.
- **FR-04:** The system should record the academic year, semester, and reason for clearance.
- **FR-05:** The system should support the clearance reasons listed on the paper form, including an option to specify another reason.
- **FR-06:** The system should show the student which clearance offices apply to their café-user category.
- **FR-07:** The system should allow students to view the progress and recorded decisions for their request.

### 4.2 Office clearance

- **FR-08:** The system should allow authorized staff to view clearance requests relevant to their assigned office.
- **FR-09:** Staff should be able to record the outcome of their office's clearance check.
- **FR-10:** Staff should be able to record a reason or note when needed.
- **FR-11:** Staff should only be able to process clearance actions for their assigned office.
- **FR-12:** The system should record who performed each action and its date and time.
- **FR-13:** The system should prevent a deactivated account from performing new actions.
- **FR-14:** The system should preserve previous actions when an account is deactivated or an office assignment changes.

### 4.3 Academic advisor

- **FR-15:** The system should retain the academic advisor part of the clearance process.
- **FR-16:** The system should provide a way to record the advisor's sign-off or relevant information.

The paper form connects the advisor's reason for approval to clearance reasons other than the end of the academic year. Whether this must be a blocking step in every digital request has not yet been confirmed.

### 4.4 Registrar

- **FR-17:** The system should allow authorized Registrar staff to review submitted clearance requests.
- **FR-18:** The system should show whether the required office clearances have been recorded.
- **FR-19:** The Registrar should be able to record the final review and sign-off.
- **FR-20:** The system should record the date the Registrar receives and processes the completed clearance.
- **FR-21:** The system should maintain a record that can support the current practice of providing a copy to the student and retaining a copy for the Registrar.

The university's decision on whether the digital record can replace either physical copy is not yet known.

### 4.5 Administration

- **FR-22:** An administrator should be able to create and manage staff accounts.
- **FR-23:** An administrator should be able to assign a staff member to an office.
- **FR-24:** An administrator should be able to change an assignment or deactivate an account without deleting historical clearance actions.
- **FR-25:** The system should keep a history of staff office assignments.

### 4.6 Records and search

- **FR-26:** The system should store clearance request and action history.
- **FR-27:** Authorized users should be able to search for clearance records according to their permissions.
- **FR-28:** The system should keep records of completed clearances for future reference.
- **FR-29: Download Approved Clearance Document**.
           After the Registrar gives final approval, the system shall generate a PDF copy of the completed clearance form. Both the student and Registrar shall be able to download and print the document. 

---

## 5. Business rules

- **BR-01:** The initial project scope covers BiT students in their second year and above.
- **BR-02:** The Freshman Coordinator section is excluded.
- **BR-03:** Every student in scope needs Library clearance.
- **BR-04:** Every student in scope needs Housing Office clearance.
- **BR-05:** A regular café user follows the Student Café Service path.
- **BR-06:** A non-café user follows the Students Service Center path.
- **BR-07:** A student follows only one of the two café paths.
- **BR-08:** The order of visits to the non-Registrar offices is not fixed in this specification.
- **BR-09:** Only authorized staff may process clearance for an office.
- **BR-10:** A staff member may process clearance only for their assigned office.
- **BR-11:** Each staff member must use an individual account.
- **BR-12:** Each clearance action must retain the identity of the person who performed it and its timestamp.
- **BR-13:** Account deactivation and office reassignment must not delete historical actions.
- **BR-14:** A deactivated staff account cannot perform new actions.
- **BR-15:** The Registrar performs the final review and sign-off in the current process.
- **BR-16:** The current process produces a copy for the student and a copy retained by the Registrar.

### 5.1 Rules that still need confirmation

The following are not treated as confirmed requirements:

- **TBR-01:** An office may withhold its clearance sign-off while a student has an unresolved issue with that office. This seems to be how the process works, but it needs confirmation.
- **TBR-02:** Whether the academic advisor sign-off must block a request for particular clearance reasons needs confirmation.

---

## 6. Non-functional requirements

The system should:

- **NFR-01 – Security:** Require users to sign in before accessing protected functions.
- **NFR-02 – Authorization:** Enforce permissions on the server side, not only by hiding buttons or pages.
- **NFR-03 – Privacy:** Prevent students from viewing other students' private clearance records.
- **NFR-04 – Accountability:** Keep a reliable history of clearance actions and the staff members who performed them.
- **NFR-05 – Data integrity:** Prevent unauthorized changes to important clearance records.
- **NFR-06 – Usability:** Use clear labels and straightforward navigation for students and staff.
- **NFR-07 – Maintainability:** Organize the application so that features can be updated without rewriting unrelated parts.
- **NFR-08 – Reliability:** Protect stored records from accidental loss and plan for regular backups.
- **NFR-09 – Compatibility:** Work through commonly used modern web browsers.

Specific performance, availability, backup-retention, and accessibility targets will be decided during design and testing.

---

## 7. Technology and implementation direction

The planned technology stack is:

- **Python** and **Django** for the backend.
- **PostgreSQL** for the database.
- **HTML**, **CSS**, and **JavaScript** for the user interface.

Exact software versions and hosting arrangements will be selected later after checking compatibility and project needs.

The system is planned as a web application so students and authorized staff can access it through a browser. The final hosting and network-access arrangements have not yet been decided.

---

## 8. Constraints and assumptions

- The existing paper clearance form is the main reference for the current process.
- The project is initially designed for BiT students in their second year and above.
- The project does not assume that the university has approved replacing paper signatures with electronic or digital signatures.
- The existing Registrar practice of retaining a physical copy must be respected unless the university approves a change.
- The system's use with real student records will require appropriate university permission.
- The exact approval authority, hosting environment, and integration requirements are not yet known.

---

## 9. Outside the initial scope

The following are not included as confirmed features of the first version:

- Replacing all paper records with digital records.
- Legally recognized cryptographic digital signatures.
- Purchasing or using signature hardware such as smart cards or USB tokens.
- Integrating with other university systems.
- Changing the university's official clearance policy.
- Automating decisions that currently require an authorized person's judgement.

These may be considered later if the university approves them and the project has the necessary resources.

---

## 10. Questions to resolve

These questions should be discussed with the relevant university offices before the requirements are finalized.

| Question                                                                                  | Who can help clarify it?                               |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Who is officially responsible for approving changes to the clearance process?             | Registrar leadership                                   |
| What exactly do Student Café Service and Students Service Center check before signing?    | The two offices                                        |
| Under what conditions can an office refuse or delay clearance?                            | Each clearance office                                  |
| Is the academic advisor sign-off required for every student, or only for certain reasons? | Registrar and academic administration                  |
| Which staff positions are authorized to sign for each office?                             | Heads or responsible staff of each office              |
| Can the system's electronic approval be accepted, or must a handwritten signature remain? | Registrar leadership and relevant university authority |
| Must the Registrar continue keeping a physical copy?                                      | Registrar                                              |
| What student information can the system obtain from existing university records?          | Registrar and ICT                                      |
| Where may the system be hosted, and what security rules must it follow?                   | University ICT                                         |
| What should happen if a student disputes a clearance decision?                            | Registrar and relevant offices                         |

The answers should be recorded as they are confirmed. Until then, the system design should remain flexible and should not assume an answer.

---

## 11. Initial acceptance checks

The first version can be considered ready for review when these checks pass:

1. An eligible student can create and view their own clearance request.
2. The system assigns the correct café clearance path based on the student's category.
3. Library and Housing clearance are included for every student in scope.
4. A staff member can process only the office they are assigned to.
5. The system records the staff member and timestamp for each clearance action.
6. A deactivated staff member cannot perform new actions.
7. Previous clearance actions remain available after staff deactivation or reassignment.
8. Registrar staff can review the required clearance actions and record the final sign-off.
9. Students cannot access another student's private clearance information.

These checks will be refined as the requirements are verified and the system is designed.

---

## 12. Revision history

| Version | Date             | Description                                                                                                          | Status        |
| ------- | ---------------- | -------------------------------------------------------------------------------------------------------------------- | ------------- |
| 0.1     | 28 November 2026 | Initial requirements draft based on the paper form and early research.                                               | Superseded    |
| 0.2     | 28 November 2026 | Added staff authorization and account-management rules.                                                              | Superseded    |
| 0.3     | 4 December 2026  | Consolidated the researched requirements, simplified the wording, and identified details still needing confirmation. | Current draft |

**Document status:** This SRS is a working draft. It should be reviewed and updated as more information is confirmed with the university.
