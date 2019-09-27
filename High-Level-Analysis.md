# High level context diagram
![High level Design](https://github.com/gcivil-nyu-org/fall2019-cs-gy-6063-team-one/blob/master/high%20level%20context%20diagram%20v2.png)
# User personas
## Employer
This user is an employer who is acting as a representative of their NYC-based organization and looking to find, interview, and hire job applications for their vacant positions. An employer can register for an account, post a job listing, filter/prioritize/review submitted applications, schedule interviews, accept/reject candidates, and search for job postings created by other organizations. 
## Candidate
This user is an individual who is seeking employment at an NYC-based organization. A candidate can register for an account, build their profile, search for job postings, apply to job postings, view the status of submitted applications, schedule interviews, and accept/reject offers. 
## Provider
This is not the user, but rather the database system which is going to be used to store our schemas (user credentials, job listings, etc.) and will process are database queries to serve the requests of the other users (employers, candidates, and administrators). 
## Administrator
This user will be able to update emails and passwords of the users of this application
# Epics
## Candidate Registration
Candidates will be able to register here. They will have to enter information such as Name, DOB, email address, etc., along with an option to upload their resume.The registration will fail if the same email address is used. 
## Employer Registration
Employers can register here. Employers will enter information such as Company Name, Current Number of employees, HQ location, contact details etc. The registration will fail if the employer tries to login with an email address that already exists or an email address whose domain already exists within our application.
## Candidate Login
The candidate will be able to login, by providing either their username(email address)/password or login using google. The login fails if any of the credentials entered is wrong. 
## Employer Login
The employer will be able to login, by providing either their username(email address)/password or login using google. The login fails if any of the credentials entered is wrong. 
## Candidate Profile Page
The candidate will be able to view all the necessary candidate's information, which is only editable by the logged in candidate, for the logged in candidate's profile. If other users are viewing this page, it contains non editable fields.
## Employer Profile Page
This employer will be able to view all details pertaining to their company, which also has editable fields. This is only visible to the employer. The fields would be name, description, contact info etc. They will also be able to change their company logo here. 
## View/Search/Filter Job Listings
Both the candidates and the employers will be able to see the Job Listings, which will contain all the jobs posted by any company/employer. The functionality for both employer and the candidate will be identical, where they can search for jobs, filter jobs etc. 
## Job Details Page
Once a user clicks on one of the job listings, they will be able to see a Jobs details page, which will contain all information about the job, such as title, position, salary, company, posted date etc. The employer can only view this page, with no additional functionality, whereas the candidate can choose to apply to this job. The candidate will also see an application status, if they have already applied to the job. 
## Public Employer Details Page
The employer will also be able to expose a publicly accessible(to users who are registered to Uplyft) profile page, which will contains all non-sensitive company data, along with their top job listings. Any candidate/employer will be able to view this page.
## Comparing Jobs/Candidates
Here, based on the type of user, the comparison changes. The employer can compare candidates and the candidates can compare jobs. For each type of comparison, we will have different fields in the comparison table. For example, to compare jobs, we will have the Job Position, Salary etc, whereas to compare candidates, we will have fields like Experience, Skills etc
## Update Emails and Password
The administrator will be able to update the email address and passwords of the users of this application.
## Review/Accept/Reject Applications
An employer will be able to review and accept/reject applications. 
## View Status of Submitted Applications 
A candidate will be able to view a summary of all submitted applications. The summary will include a link to the original job details page, the status of the application (DRAFT, SUBMITTED, OFFERED, REJECTED), date of submission, and date of application response. 