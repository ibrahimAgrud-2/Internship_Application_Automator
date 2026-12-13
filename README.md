\# Internship Application Automator



\## Project Background



I took end-to-end development responsibility for a web application developed for a company to digitalize its internship application and intern management processes, reduce manual workload, and improve operational efficiency.



I designed the database using \*\*Microsoft SQL Server\*\* and developed the backend infrastructure using \*\*ASP.NET Core\*\*, \*\*Entity Framework Core\*\*, and \*\*RESTful APIs\*\*. I also integrated the frontend interface with the backend services to deliver a complete web application.



Throughout the development process, I worked on database design, layered architecture, business logic, API development, and frontend integration.



\## Project Overview



\*\*Internship Application Automator\*\* is a web-based application designed to manage the entire internship lifecycle, from application submission to intern management.



The application provides a centralized platform where applicants, authorized company users, and interns can interact throughout the internship process.



\### Key Features



\- \*\*Internship Applications:\*\* Applicants can submit internship applications through the web application.

\- \*\*Application Management:\*\* Authorized company users can review and approve internship applications.

\- \*\*Email Notifications:\*\* Applicants receive email notifications when their applications are accepted.

\- \*\*Project Management:\*\* Accepted interns can view the projects assigned to them.

\- \*\*Task Management:\*\* Interns can access and track their assigned tasks.

\- \*\*Internal Messaging:\*\* Interns can communicate with company personnel through the application.



\## Technologies \& Tools



| Technology | Purpose |

|---|---|

| C# | Backend development |

| ASP.NET Core | Web application and API development |

| Entity Framework Core | ORM and database operations |

| Microsoft SQL Server | Relational database |

| RESTful API | Backend–frontend communication |

| Vue.js | Frontend development |



\## Architecture



The backend follows a layered architecture based on separation of concerns.



The application uses the following three-layer structure:



\*\*1. Data Access Layer\*\*



Responsible for database interactions and data retrieval operations. Entity Framework Core is used with the Database First approach.



\*\*2. Business Layer\*\*



Contains business rules, application logic, and operations that coordinate data access with application requirements.



\*\*3. API Layer\*\*



Exposes RESTful endpoints, handles incoming HTTP requests, and provides communication between the frontend and backend.



\*\*DTOs (Data Transfer Objects)\*\* are shared across these three layers to standardize data transfer and maintain clear boundaries between application components.



The frontend communicates with the backend through RESTful API endpoints.



\## Project Structure



```text

Internship\_Application\_Automator/

│

├── EF\_InternApplicationAutomator.DataAccess/

│

├── EF\_InternApplicationAutomator.Business/

│

├── EF\_InternApplicationAutomator/

│

├── InternAutomator.WebClient.Vue/

│

├── Shared/

│

├── main.sql

│

└── EF\_InternApplicationAutomator.sln

```



\## Database



The application uses \*\*Microsoft SQL Server\*\* as its relational database management system.



The database was designed and implemented using the \*\*Database First\*\* approach with Entity Framework Core.



Instead of using Entity Framework Core Migrations, the database schema is managed through SQL scripts.



The `main.sql` file is included in the repository.



\## Getting Started



\### Prerequisites



\- .NET SDK

\- Microsoft SQL Server

\- SQL Server Management Studio (SSMS)

\- Node.js and npm

\- Visual Studio or another compatible IDE



\### Installation



1\. Clone the repository:



```bash

git clone https://github.com/ibrahimAgrud-2/Internship\_Application\_Automator.git

```



2\. Navigate to the project directory:



```bash

cd Internship\_Application\_Automator

```



3\. Create the database in SQL Server using the provided `main.sql` script.



4\. Configure the database connection string in the backend application settings.



5\. Restore the backend dependencies:



```bash

dotnet restore

```



6\. Navigate to the Vue frontend directory:



```bash

cd InternAutomator.WebClient.Vue

```



7\. Install frontend dependencies:



```bash

npm install

```



8\. Configure the frontend API base URL and run the backend and frontend applications.



\## Author



\*\*İbrahim Ağrü\*\*



\- GitHub: \[@ibrahimAgrud-2](https://github.com/ibrahimAgrud-2)

\- LinkedIn: \[İbrahim Ağrü](https://linkedin.com/in/ibrahimagrud34/)

