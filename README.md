**CURRENT STATUS: FUNCTIONAL.
**
The Internship Application Management System is a relational database and REST API designed to track student internship applications, available internship postings, recruiter assignments, and final hiring or rejection outcomes. It supports prospective applicants browsing open postings and managing their own applicant profiles, while restricting posting management, applicant analytics, and official hiring decisions to HR administrators.

MAKE SURE TO READ CURL Statement.md

**USE CASES:
**Every endpoint requires a valid session token (Authorization: Bearer <token>) unless marked Anyone (Public).

1: Register a User Account — Anyone (for APPLICANT role) or ADMIN (for ADMIN role). Allows a prospective student to self-register an APPLICANT account, or allows an authenticated ADMIN to create new ADMIN or APPLICANT accounts.

2: Log In — Anyone. Authenticates a user via username and password against their stored bcrypt hash and issues an 8-hour session token.

3: Log Out — Any logged-in user (APPLICANT, ADMIN). Ends the caller's active session by invalidating their current bearer token.

4: List All User Accounts — ADMIN only. Retrieves an alphabetical list of all registered usernames and their assigned roles.

5: Browse Open Internship Postings (View) — Anyone (Public). Retrieves currently open internship postings via OPEN_POSTINGS_VIEW, hiding internal HR contacts and closed postings.

6: View All Internship Postings and Application Counts — Anyone (Public). Lists all internship postings alongside the aggregated count of associated applications.

7: View Unapplied Internship Postings — ADMIN only. Identifies internship postings that currently have zero records in INTERNSHIP_APPLICATION using a subquery.

8: Create an Internship Posting — ADMIN only. Adds a new internship posting with title, division, company, location, required technical skills, HR contact, salary, dates, and application status.

9: Update an Internship Posting — ADMIN only. Modifies an existing internship posting's details, salary, dates, or whether it is accepting applications.

10: Delete an Internship Posting — ADMIN only. Removes an internship posting that is not referenced by existing applications.

11: Create an Applicant Profile — Any logged-in user (APPLICANT, ADMIN). Submits a new applicant profile record linked to the caller's session username.

12: View Single Applicant Profile — Any logged-in user (APPLICANT, ADMIN). Retrieves an applicant's summary by ID (APPLICANT users may only view their own records; ADMIN users may view any record).

13: Update an Applicant Profile — Any logged-in user (APPLICANT, ADMIN). Updates an existing applicant record (APPLICANT users may only modify their own records; ADMIN users may modify any record).

14: Delete an Applicant Profile — Any logged-in user (APPLICANT, ADMIN). Deletes an applicant record (APPLICANT users may only delete their own records; ADMIN users may delete any record).

15: List All Applicants and Filter by Class Year — ADMIN only. Retrieves all applicants sorted alphabetically by last name, or filters the applicant pool by graduation class year.

16: View Applications for an Applicant — Any logged-in user (APPLICANT, ADMIN). Retrieves matching internship postings, hiring managers, and recruiters for an applicant (APPLICANT users may only view their own applications; ADMIN users may view any applicant's applications).

17: Hire an Applicant — ADMIN only. Atomically updates the applicant's status to accepted (Accepted = 1, Pending = 0, Rejected = 0) and inserts an employment record into STUDENT_HIRED using a locking read (SELECT ... FOR UPDATE).

18: View Unified Hiring and Denial Decisions — ADMIN only. Combines hired candidates (STUDENT_HIRED) and rejected candidates (DENIED_APPLICANT) using a UNION query to display all finalized applicant outcomes.

19: View High-Demand Division Analytics — ADMIN only. Aggregates applicant counts by Division_Applied and returns divisions whose applicant volume meets or exceeds the average across all divisions.

**API DOCUMENT INFORMATION:
**Authentication and User Management Endpoints

1. POST /users
Description: Register a new user account (UC-1).
Who may call: Anyone (for role APPLICANT or omitted role); ADMIN only (for role ADMIN).
Row-level check: None.
Request:
Path/Query params: None.
JSON body: { "username": "string (1–50 chars, required)", "password": "string (>= 8 chars, required)", "role": "string (optional: 'APPLICANT' | 'ADMIN', defaults to 'APPLICANT')" }
Success (201 Created): { "username": "chris_app", "role": "APPLICANT" }
Errors: 400 malformed JSON, missing/blank/over-50-char username, password under 8 chars, or invalid role; 401unauthenticated caller requesting ADMIN role; 403 logged-in APPLICANT requesting ADMIN role; 409 username already taken.

2. POST /login
Description: Authenticate user credentials and start an 8-hour session (UC-2).
Who may call: Anyone.
Row-level check: None.
Request:
Path/Query params: None.
JSON body: { "username": "string", "password": "string" }
Success (200 OK): { "token": "43-character-base64-session-token" }
Errors: 400 malformed JSON; 401 missing/blank credentials, unknown username, or incorrect password.


3. POST /logout
Description: Invalidate the current session token (UC-3).
Who may call: Any logged-in user (APPLICANT, ADMIN).
Row-level check: Deletes only the session row matching the caller's bearer token.
Request: None (uses Authorization: Bearer <token> header).
Success (204 No Content): Empty body.
Errors: 401 missing, invalid, or expired bearer token.


4. GET /users
Description: List all registered user accounts alphabetically (UC-4).
Who may call: ADMIN only.
Row-level check: None.
Request: None.
Success (200 OK): [ { "username": "admin_hr", "role": "ADMIN" }, { "username": "chris_app", "role": "APPLICANT" } ]
Errors: 401 missing, invalid, or expired token; 403 caller does not have the ADMIN role.
Internship Posting Endpoints


5. GET /postings/open
Description: Retrieve currently open internship postings from OPEN_POSTINGS_VIEW without internal HR contact details (UC-5).
Who may call: Anyone (Public).
Row-level check: Enforced by OPEN_POSTINGS_VIEW (WHERE Accepting_Applications = 1; hides HR_Contactand Accepting_Applications).
Request: None.
Success (200 OK): [ { "Posting_ID": 999, "Intern_Title": "Test Position Intern", "Division": "Test Division", "Company": "A Test", "City": "Geneva", "Country": "United States", "Technical_Skill_Required": "SQL, Agile, Jira", "Salary": 70000, "Start_Date": "2027-06-01", "End_Date": "2027-08-15" } ]
Errors: 404 no open internship postings found.

6. GET /posting
Description: List all internship postings along with their total application count (UC-6).
Who may call: Anyone (Public).
Row-level check: None.
Request: None.
Success (200 OK): [ { "Posting_ID": 999, "Intern_Title": "Test Position Intern", "Division": "Test Division", "Company": "A Test", "City": "Geneva", "Salary": 70000, "Start_Date": "2027-06-01", "End_Date": "2027-08-15", "Accepting_Applications": true, "applicationCount": 1 } ]
Errors: 404 no internship postings found.

7. GET /postings/unapplied
Description: List internship postings that have no associated applications (UC-7).
Who may call: ADMIN only.
Row-level check: None.
Request: None.
Success (200 OK): [ { "Posting_ID": 998, "Intern_Title": "Data Analyst Intern", "Division": "Risk", "Company": "A Test", "City": "Geneva", "Salary": 70000, "Start_Date": "2027-06-01", "End_Date": "2027-08-15", "Accepting_Applications": true, "applicationCount": 0 } ]
Errors: 401 unauthenticated; 403 caller is not an ADMIN; 404 no unapplied postings found.

8. POST /postings
Description: Create a new internship posting (UC-8).
Who may call: ADMIN only.
Row-level check: None.
Request:
Path/Query params: None.
JSON body: { "Intern_Title": "string (1–50)", "Division": "string (1–50)", "Company": "string (1–50)", "City": "string (1–30)", "Country": "string (optional, <=60)", "Technical_Skill_Required": "string (1–100)", "HR_Contact": "string (optional, <=30)", "Salary": "int (>=0)", "Start_Date": "YYYY-MM-DD", "End_Date": "YYYY-MM-DD (>= Start_Date)", "Accepting_Applications": "boolean" }
Success (201 Created): { "Posting_ID": 999, "Intern_Title": "Test Position Intern", "Division": "Test Division", "Company": "A Test", "City": "Geneva", "Salary": 70000, "Start_Date": "2027-06-01", "End_Date": "2027-08-15", "Accepting_Applications": true, "applicationCount": 0 }
Errors: 400 malformed JSON, missing/blank/too-long fields, negative salary, or End_Date < Start_Date; 401unauthenticated; 403 caller is not an ADMIN.

9. PUT /postings/{id}
Description: Update an existing internship posting by ID (UC-9).
Who may call: ADMIN only.
Row-level check: None.
Request:
Path parameter: id (int, Posting_ID).
JSON body: Same fields and types as POST /postings.
Success (200 OK): Updated Posting JSON object ({ "Posting_ID": 5, ... }).
Errors: 400 non-numeric id or body validation error; 401 unauthenticated; 403 caller is not an ADMIN; 404 no posting with Posting_ID = id.

10. DELETE /postings/{id}
Description: Delete an internship posting by ID (UC-10).
Who may call: ADMIN only.
Row-level check: None.
Request:
Path parameter: id (int, Posting_ID).
Success (204 No Content): Empty body.
Errors: 400 non-numeric id; 401 unauthenticated; 403 caller is not an ADMIN; 404 no posting with Posting_ID = id; 409 posting is referenced by a row in INTERNSHIP_APPLICATION (ON DELETE RESTRICT).

**Applicant, Application, Hiring, and Analytics Endpoints
**

11. POST /applicants
Description: Create a new applicant profile record (UC-11).
Who may call: Any logged-in user (APPLICANT, ADMIN).
Row-level check: Automatically sets APPLICANT.username to the authenticated caller's session username.
Request:
Path/Query params: None.
JSON body: { "First_Name": "string (1–50)", "Last_Name": "string (1–50)", "Middle_Name": "string (optional)", "College": "string (1–100)", "Class_Year": "int (2000–2040)", "Division_Applied": "string (1–50)", "Intern_Title_Applied": "string (1–50)", "email": "string (1–100, contains '@')", "City": "string (1–50)", "State": "string (optional)", "Zip_Code": "string (1–20)", "HouseNumber": "int (>0)", "Street_Address": "string (1–100)", "International": "boolean", "Country_If_Not_USA": "string (optional)", "Interview_Availibilty": "string (optional)", "Interview_Scheduled": "boolean", "Accepted": "boolean", "Pending": "boolean", "Rejected": "boolean" }
Success (201 Created): { "Applicant_ID": 11, "First_Name": "Jane", "Last_Name": "Doe", "Class_Year": 2027 }
Errors: 400 malformed JSON or field validation failure; 401 unauthenticated.

12. GET /applicants/{id}
Description: Retrieve a single applicant's summary by ID (UC-12).
Who may call: Any logged-in user (APPLICANT, ADMIN).
Row-level check: APPLICANT users can only read rows where APPLICANT.username matches their session username (WHERE Applicant_ID = ? AND username = ?); ADMIN users can read any row.
Request:
Path parameter: id (int, Applicant_ID).
Success (200 OK): { "Applicant_ID": 1, "First_Name": "Christopher", "Last_Name": "Robles", "Class_Year": 2026 }
Errors: 400 non-numeric id; 401 unauthenticated; 404 no such applicant OR applicant belongs to another user.

13. PUT /applicants/{id}
Description: Update an applicant's profile information by ID (UC-13).
Who may call: Any logged-in user (APPLICANT, ADMIN).
Row-level check: APPLICANT users can only update rows where APPLICANT.username matches their session username (WHERE Applicant_ID = ? AND username = ?); ADMIN users can update any row.
Request:
Path parameter: id (int, Applicant_ID).
JSON body: Same fields and types as POST /applicants.
Success (200 OK): { "Applicant_ID": 1, "First_Name": "Christopher", "Last_Name": "Robles", "Class_Year": 2026 }
Errors: 400 non-numeric id or field validation failure; 401 unauthenticated; 404 no such applicant OR applicant belongs to another user.

14. DELETE /applicants/{id}
Description: Delete an applicant record by ID (UC-14).
Who may call: Any logged-in user (APPLICANT, ADMIN).
Row-level check: APPLICANT users can only delete rows where APPLICANT.username matches their session username (WHERE Applicant_ID = ? AND username = ?); ADMIN users can delete any row.
Request:
Path parameter: id (int, Applicant_ID).
Success (204 No Content): Empty body.
Errors: 400 non-numeric id; 401 unauthenticated; 404 no such applicant OR applicant belongs to another user; 409applicant is referenced in STUDENT_HIRED or DENIED_APPLICANT.

15. GET /applicants/all
Description: List all applicants sorted alphabetically by last name (UC-15).
Who may call: ADMIN only.
Row-level check: None.
Request: None.
Success (200 OK): [ { "Applicant_ID": 1, "First_Name": "Christopher", "Last_Name": "Robles", "Class_Year": 2026 }, ... ]
Errors: 401 unauthenticated; 403 caller is not an ADMIN; 404 no applicants found.

16. GET /applicants-classYear={id}
Description: Filter applicants by graduation class year, sorted by last name (UC-15).
Who may call: ADMIN only.
Row-level check: None.
Request:
Path parameter: id (int, class year between 2000 and 2040).
Success (200 OK): [ { "Applicant_ID": 1, "First_Name": "Christopher", "Last_Name": "Robles", "Class_Year": 2026 } ]
Errors: 400 non-numeric or out-of-range class year; 401 unauthenticated; 403 caller is not an ADMIN; 404 no applicants found for that class year.

17. GET /applicants/{id}/applications
Description: Retrieve matching internship postings and application details for an applicant via a 3-table join (UC-16).
Who may call: Any logged-in user (APPLICANT, ADMIN).
Row-level check: APPLICANT users can only query rows where a.username matches their session username (WHERE a.Applicant_ID = ? AND a.username = ?); ADMIN users can query any applicant's applications.
Request:
Path parameter: id (int, Applicant_ID).
Success (200 OK): [ { "Applicant_ID": 1, "First_Name": "Christopher", "Last_Name": "Robles", "Posting_ID": 999, "Intern_Title": "Test Position Intern", "Division": "Test Division", "Company": "A Test", "City": "Geneva", "Salary": 70000, "Hiring_Manager": "M. Chen", "Recuiter": "S. Jenkins", "Returning_Applicant": false } ]
Errors: 400 non-numeric id; 401 unauthenticated; 404 no applications found, no such applicant, OR applicant belongs to another user.

18. POST /applicants/{id}/hire
Description: Hire an applicant in a single atomic transaction using a locking read (SELECT ... FOR UPDATE), updating APPLICANT and inserting into STUDENT_HIRED (UC-17).
Who may call: ADMIN only.
Row-level check: None.
Request:
Path parameter: id (int, Applicant_ID).
JSON body: { "Internship_Company": "string (1–100)", "Office_City": "string (1–50)", "Office_State": "string (optional, <=50)", "Office_Country": "string (1–60)", "Education": "boolean", "Finance": "boolean", "Health": "boolean", "Media_Communications": "boolean", "Public_Service_Law_NonProfit_NGO": "boolean", "Intern_Title": "string (1–50)", "Returning_Intern": "boolean" }
Success (201 Created): { "Emp_ID": 1, "Applicant_ID": 3, "Internship_Company": "DTCC", "Office_City": "Jersey City", "Office_State": "NJ", "Office_Country": "United States", "Education": false, "Finance": true, "Health": false, "Media_Communications": false, "Public_Service_Law_NonProfit_NGO": false, "Intern_Title": "Product Management Intern", "Returning_Intern": false }
Errors: 400 non-numeric id or missing/too-long fields; 401 unauthenticated; 403 caller is not an ADMIN; 404 no applicant with Applicant_ID = id; 409 applicant already has Accepted = 1 or Rejected = 1; 503 transaction rolled back after maximum deadlock/lock-wait-timeout retries.

19. GET /applicants/decisions
Description: Retrieve a unified alphabetical feed of all hired (STUDENT_HIRED) and denied (DENIED_APPLICANT) applicants using UNION (UC-18).
Who may call: ADMIN only.
Row-level check: None.
Request: None.
Success (200 OK): [ { "Applicant_ID": 1, "First_Name": "Christopher", "Last_Name": "Robles", "Division_Applied": "Testing Division", "Decision": "HIRED", "Details": "Testing Division at A Test" } ]
Errors: 401 unauthenticated; 403 caller is not an ADMIN; 404 no finalized decisions found.

20. GET /analytics/divisions
Description: Retrieve divisions whose applicant count is greater than or equal to the average applicant count across all divisions (UC-19).
Who may call: ADMIN only.
Row-level check: None.
Request: None.
Success (200 OK): [ { "Division_Applied": "Technology", "applicantCount": 5 } ]
Errors: 401 unauthenticated; 403 caller is not an ADMIN; 404 no division analytics found.
