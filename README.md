NYARWAYA KENNY
System Documentation

1. System Overview
This is a RESTful backend system designed to manage student registrations, course management, and enrollment processes. Transitioned from PHP to a modern Node.js (Express) architecture using MySQL for relational data storage.

2. Database Design (ERD)
The system utilizes a relational database with a many-to-many relationship between Students and Courses, resolved by a junction table named enrollments.
Entity Relationship Diagram (ERD)

3. Process Logic (DFD)
The Data Flow Diagram (DFD) Level 0 (Context Diagram) shows how data interacts between the external entity (User/Client) and the system.

4. Technical Implementation (Node.js + Express)
API Endpoints Documentation
Feature	Method	Endpoint	Request Body (JSON)	Description
Register Student	POST	/students	{ "full_name": "...", "email": "..." }	Creates a new student record.
List Students	GET	/students	None	Returns all student records.
Add Course	POST	/courses	{ "course_name": "...", "description": "..." }	Creates a new course.
List Courses	GET	/courses	None	Returns all course records.
Enroll Student	POST	/enrollments	{ "student_id": 1, "course_id": 2 }	Links a student to a course.
View Enrollments	GET	/enrollments	None	Returns list of all enrollments with names.

5. Security & Performance
1. Prepared Statements: The system uses ? placeholders in SQL queries to prevent SQL Injection attacks.
2. Connection Pooling: Uses mysql2 pooling to handle multiple concurrent requests efficiently, ensuring high performance.
3. Data Integrity: Foreign key constraints in the enrollments table ensure that you cannot enroll a non-existent student or into a non-existent course.

6. Setup Instructions
1.Database: Import the SQL schema provided in Task 2 of the practical guide.
2.Environment: - Install Node.js.
                -Run npm install express mysql2
3.Execution: Run the server using node server.js.
4.Testing: Use Postman or cURL to send JSON requests to http://localhost:3000.
