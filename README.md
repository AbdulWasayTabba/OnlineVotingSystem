# Online Voting System

An election-management web app built with **ASP.NET Core 8 MVC**, Entity Framework Core and SQL Server — a team project for the Software Construction & Development (SCD) course.

Three roles — **Admin**, **Candidate** and **Voter** — each get their own dashboard. Admins create elections and approve people, candidates apply and track their votes, voters cast one vote per election, and results become public once an admin publishes them.

## Features (as implemented in the code)

**Voter**
- Register (name, email, phone, CNIC — each unique) and log in once an admin has verified the account
- See active elections and the approved candidates in them
- Cast a vote — rejected if the election is inactive or outside its start/end window, if the voter already voted in it, or if the candidate is not approved
- Confirmation email after voting; view published results; edit profile

**Candidate**
- Register with party name/symbol, manifesto, biography; dashboard stays locked until an admin approves the application
- Register for an election, view results, edit profile

**Admin**
- Dashboard statistics; create, edit and manage elections
- Verify voters, approve or reject candidates (each sends an email through MailKit/SMTP)
- Publish results; active elections past their end date are switched to inactive

**Public**
- `/PublicResult` lists elections whose results are published, with per-election details — no login needed

## Architecture

```
Controllers  (Admin, Auth, Candidate, Voter, PublicResult, Home)
    │  role-based [Authorize(Roles = "...")]
Services     (Auth, Token, Admin, Voter, Candidate, Email)
    │
Repositories (Election, Voter, User, Candidate)  — interface + implementation
    │
ApplicationDbContext (EF Core, SQL Server, migrations + seed data)
```

- **Authentication:** JWT bearer tokens stored in an HttpOnly `AuthToken` cookie (read back in `JwtBearerEvents.OnMessageReceived`); passwords hashed with **BCrypt.Net**. No ASP.NET Identity.
- **Data model:** `User` (role, CNIC, verification flags), `Candidate`, `Election`, `Vote`.
- **Seed data:** the initial migration seeds an admin account, a sample election, candidates, voters and votes (see `practice/Data/ApplicationDbContext.cs`).
- Migrations are applied automatically on startup (`context.Database.Migrate()`).

## Tech stack

C# · ASP.NET Core 8 MVC · Razor views · Bootstrap · Entity Framework Core 8 · SQL Server · JWT · BCrypt.Net · MailKit

## Running locally

Requirements: .NET 8 SDK and a SQL Server instance (LocalDB works).

```bash
git clone https://github.com/AbdulWasayTabba/OnlineVotingSystem.git
cd OnlineVotingSystem/practice
# edit appsettings.json: ConnectionStrings:DefaultConnection, JwtSettings, EmailSettings (SMTP)
dotnet run
```

The database is created and seeded on first run. Emails only send if `EmailSettings` points to a working SMTP account.

## Status

- `dotnet build` succeeds (0 errors), checked 2026-11-28. The app was not run end-to-end for this README.
- No automated tests yet.
- `.github/workflows/OnlineVotingSystem.yml` (build + Azure Web App deploy) triggers on `master`, but the default branch is `main`, so it does not currently run.
- `Program.cs` still prints a debug BCrypt hash at startup.

## Team

Muhammad Mustafa Giani · Muhammad Kumail Muhammad Ameen · Abdul Wasay Tabba · Abdul Rehman Waseem
