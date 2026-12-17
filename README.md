💼 HireHub – Job Portal
A full-stack job portal built with ASP.NET Core MVC where candidates find and apply for jobs, and employers post jobs and manage applicants.

!.NET
!ASP.NET Core MVC
!C#
!Entity Framework Core
!SQL Server
!Bootstrap

</div>

✨ Features
👩‍🎓 For Candidates
Search jobs by keyword (matches title, company, city, skills and description, with multiple words supported)
Filter by location, category, job type and experience, with paginated results
View full job details, requirements and similar jobs
Apply with a PDF resume (max 2 MB) and an optional cover letter
Track every application's status: Pending → Shortlisted / Rejected
🏢 For Employers
Post, edit, close and delete job listings
Dashboard with stats: active jobs, total applications and shortlisted candidates
View applicants for each job, open their resumes and read cover letters
Shortlist or reject applicants with one click
🔐 General
Register / Login with two roles: Candidate and Employer
Passwords stored hashed (PasswordHasher), never in plain text
Pages protected with role-based authorization ([Authorize(Roles = ...)])
Anti-forgery tokens on every form
A candidate can't apply twice to the same job (unique database constraint)
Fully responsive UI: works on mobile, tablet and desktop
🛠️ Tech Stack
Layer	Technology
Framework	ASP.NET Core MVC (.NET 10)
Language	C#
ORM	Entity Framework Core 10 (code-first)
Database	Microsoft SQL Server (LocalDB)
Authentication	Cookie authentication with role-based authorization
Front end	Razor Views, Bootstrap 5, Bootstrap Icons, custom CSS, vanilla JavaScript
IDE	Visual Studio 2026
🗂️ Project Structure
```
JobPortal/
├── Controllers/
│ ├── HomeController.cs # Home page, About
│ ├── JobsController.cs # Search, details, post/edit/delete job, apply
│ ├── AccountController.cs # Register, login, logout
│ └── DashboardController.cs # Employer & candidate dashboards, applicant status
├── Models/
│ ├── User.cs # User + Roles (Employer / Candidate)
│ ├── Job.cs # Job listing
│ ├── JobApplication.cs # Application + status
│ └── ViewModels/ # Login, Register, Search, Apply, Dashboard
├── Data/
│ ├── AppDbContext.cs # EF Core DbContext & relationships
│ └── DbSeeder.cs # Creates the database + demo data on first run
├── Helpers/UiHelper.cs # Logo colours, "2 days ago", icons
├── Views/ # Razor views for every page
└── wwwroot/
├── css/site.css # Custom theme
├── js/site.js # Animations, alerts, file name preview
└── uploads/resumes/ # Uploaded resumes (not committed)
```

Database Design
```
Users (1) ──< Jobs (1) ──< Applications >── (1) Users
Employer posts many jobs Candidate submits many applications
```

Table	Key columns
Users	Id, FullName, Email (unique), PasswordHash, Role
Jobs	Id, Title, Company, Location, JobType, Category, Salary, Experience, Description, Requirements, IsActive, EmployerId → Users
Applications	Id, JobId → Jobs, CandidateId → Users, Phone, CoverLetter, ResumePath, Status · unique (JobId, CandidateId)
🚀 Getting Started
Prerequisites
Visual Studio 2026 with the ASP.NET and web development workload (includes SQL Server LocalDB)
.NET 10 SDK
Run with Visual Studio
Clone the repository
```bash
git clone https://github.com/SyedaAttiraHashmi/.NET_MVC_JobPortal.git
```

Open JobPortal.slnx in Visual Studio
Press F5
On the first run the app creates the database automatically (HireHubDb on LocalDB) and fills it with demo jobs, so no migrations or SQL scripts are needed.

Run from the command line
```bash
cd JobPortal
dotnet run
```
Then open the URL shown in the terminal (e.g. http://localhost:5227).

🔑 Demo Accounts
Role	Email	Password
Employer	employer@demo.com	Demo@123
Candidate	candidate@demo.com	Demo@123
Note: All jobs, companies and salaries in the demo data are fictional and exist only to show how the portal works.
🧠 What I Learned
Structuring an application with the MVC pattern and keeping controllers thin
Modelling relationships in EF Core (one-to-many, cascade rules, unique indexes)
Implementing authentication and role-based authorization without ASP.NET Identity
Building dynamic LINQ queries for multi-filter search and server-side pagination
Handling file uploads safely (type and size validation, unique file names)
Designing a modern, responsive UI with Bootstrap and custom CSS
🔮 Future Improvements
Email notifications when an application's status changes
Candidate profile page with skills and saved jobs
Admin panel to manage users and moderate job posts
EF Core migrations and deployment to Azure
