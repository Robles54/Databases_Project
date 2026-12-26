CURL STATEMENTS:

Self-registering a base-level accounts:
curl -i -X POST -H "Content-Type: application/json" -d '{"username": “jane_doe", "password": "itsamystery"}' http://localhost:7070/users

Logging into an Admin account:
curl -i -X POST -H “Content-Type: application/json”

401 Wrong Password on login:
curl -i -X POST -H "Content-Type: application/json" -d '{"username": “jane_doe", "password": "wrongpassword"}' http://localhost:7070/login

Log in as a user:
curl -i -X POST -H "Content-Type: application/json" -d '{"username": “jane_doe", "password": "itsamystery"}' http://localhost:7070/login

400 Password is too short:
curl -i -X POST -H "Content-Type: application/json" -d '{"username": "shortpassword", "password": "123"}' \ http://localhost:7070/users

409 Duplicate Username:
curl -i -X POST -H “Content-Type: application/json” -d ‘{“username”: “jane_doe”, “password”: “willFailAsPlanned”}’ http://localhost:7070/users

401 An Unauthenticated Person trying to create an ADMIN account:
curl -i -X POST -H "Content-Type: application/json" -d '{"username": "fakeadmin", "password": "password123", "role": "ADMIN"}' http://localhost:7070/users

403 An APPLICANT tries to create an ADMIN account:
curl -i -X POST -H "$CHRIS" -H "Content-Type: application/json" -d '{"username": “jane_doe", "password": "itsamystery", "role": "ADMIN"}' http://localhost:7070/users

201 Logged In Admin creates another admin account
curl -i -X POST -H "$ADMIN" -H "Content-Type: application/json" \ -d '{"username": "second_admin", "password": "password123", "role": "ADMIN"}' \ http://localhost:7070/users

401 Unauthorized: Missing token on protected endpoint 
curl -i http://localhost:7070/applicants/1 

# 401 Unauthorized: Invalid/made-up token
curl -i -H "Authorization: Bearer not-a-valid-token-12345"http://localhost:7070/applicants/1

# 200 OK: Anyone can view open postings via OPEN_POSTINGS_VIEW (no token needed)
curl -i http://localhost:7070/postings/open

# 200 OK: Anyone can view postings summary (no token needed)
curl -i http://localhost:7070/posting

# 200 OK: Jane Doe (APPLICANT) reads her own Applicant record (ID 1)
curl -i -H "$JANE" http://localhost:7070/applicants/1

# 404 Not Found: Jane tries to read Andy's Applicant record (ID 3) — row-level check hides existence!
curl -i -H "$JANE" http://localhost:7070/applicants/3

# 404 Not Found: Jane tries to delete Andy's Applicant record (ID 3)
curl -i -X DELETE -H "$JANE" http://localhost:7070/applicants/3

# 200 OK: Admin can read ANY Applicant record (including Andy's ID 3)
curl -i -H "$ADMIN" http://localhost:7070/applicants/3

# 403 Forbidden: Jane (APPLICANT) tries to list all users, all applicants, or division analytics
curl -i -H "$JANE" http://localhost:7070/users
curl -i -H "$JANE" http://localhost:7070/applicants/all
curl -i -H "$JANE" http://localhost:7070/analytics/divisions

# 200 OK: Admin accesses all users, all applicants, decisions, and division analytics
curl -i -H "$ADMIN" http://localhost:7070/users
curl -i -H "$ADMIN" http://localhost:7070/applicants/all
curl -i -H "$ADMIN" http://localhost:7070/applicants/decisions
curl -i -H "$ADMIN" http://localhost:7070/analytics/divisions

# 403 Forbidden: Jane (APPLICANT) tries to create an internship posting
curl -i -X POST -H "$JANE" -H "Content-Type: application/json" \
  -d '{"Intern_Title":"SWE Intern","Division":"Tech","Company":"DTCC","City":"Jersey City","Country":"United States","Technical_Skill_Required":"Java, SQL","HR_Contact":"Sarah","Salary":85000,"Start_Date":"2027-06-01","End_Date":"2027-08-15","Accepting_Applications":true}' \
  http://localhost:7070/postings

# 400 Bad Request: Admin sends invalid posting (End_Date before Start_Date)
curl -i -X POST -H "$ADMIN" -H "Content-Type: application/json" \
  -d '{"Intern_Title":"Testing Intern","Division":"Testing","Company":"Test","City":"Geneva","Country":"United States","Technical_Skill_Required":"Java, SQL","HR_Contact":"Sarah","Salary":85000,"Start_Date":"2027-08-15","End_Date":"2027-06-01","Accepting_Applications":true}' \
  http://localhost:7070/postings

# 201 Created: Admin hires Applicant 3 (locks row with FOR UPDATE, updates APPLICANT, inserts STUDENT_HIRED)
curl -i -X POST -H "$ADMIN" -H "Content-Type: application/json" \
  -d '{"Internship_Company":"Test","Office_City":"Geneva","Office_State":"NY","Office_Country":"United States","Education":false,"Finance":true,"Health":false,"Media_Communications":false,"Public_Service_Law_NonProfit_NGO":false,"Intern_Title":"Testing Intern","Returning_Intern":false}' \
  http://localhost:7070/applicants/3/hire


# 409 Conflict: Admin tries to hire Applicant 3 a second time
curl -i -X POST -H "$ADMIN" -H "Content-Type: application/json" \
  -d '{"Internship_Company":"Test","Office_City":"Geneva","Office_State":"NY","Office_Country":"United States","Education":false,"Finance":true,"Health":false,"Media_Communications":false,"Public_Service_Law_NonProfit_NGO":false,"Intern_Title":"Testing Intern","Returning_Intern":false}' \
  http://localhost:7070/applicants/3/hire

# 204 No Content: Log out
curl -i -X POST -H "$JANE" http://localhost:7070/logout
