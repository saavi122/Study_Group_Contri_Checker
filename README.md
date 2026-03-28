# Smart Group Project Contribution Tracker

- A full-stack web application designed to track, analyze, and visualize individual contributions in group projects using GitHub activity and task management data. The system provides transparent insights and supports fair performance evaluation.
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Problem Statement
- In group projects, individual contributions are often difficult to measure, leading to unequal effort distribution and unfair grading. This application addresses the issue by providing data-driven contribution tracking and analysis.
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Features
- Contribution tracking using GitHub activity (commits, pull requests)
- Task assignment and progress monitoring
- Interactive analytics dashboard for performance visualization
- Automated performance reports with grading insights
- Identification of high and low contributors within a team
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
Tech Stack

- Frontend( React.js, Tailwind CSS)
- Backend (Microservices -> Node.js, Express.js)
- Architecture -> Microservices architecture (independent services for user, contribution, analytics, etc.)
- Database (MySQL)
- Other Tools (GitHub API, Chart libraries (Chart.js / Recharts))
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
System Architecture
The backend is divided into independent microservices:

- User Service – Handles authentication and user management
- Contribution Service – Fetches and processes GitHub activity
- Task Service – Manages task assignment and tracking
- Analytics Service – Computes contribution metrics and generates reports

  Each service communicates via APIs and can be deployed independently for better scalability and maintainability.
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Installation and Setup

-> Clone the Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

-> Backend Setup (Node.js Microservices)
For each service:

cd service-name
npm install
npm start

Repeat the above steps for all microservices (user-service, contribution-service, etc.).

-> Frontend Setup
cd frontend
npm install
npm start

-> Environment Variables
Create .env files for each service:

    PORT=5000
    DATABASE_URL=your_database_url
    GITHUB_TOKEN=your_github_token
    JWT_SECRET=your_secret_key
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
How It Works

1. GitHub data is fetched via the Contribution Service
2. Task data is managed through the Task Service
3. Analytics Service processes and computes performance metrics
4. Frontend visualizes insights through dashboards
5. Reports are generated for fair evaluation
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
Future Enhancements

- AI-based contribution scoring
- Peer review and feedback system
- Real-time collaboration tracking
- Integration with tools such as Jira and Trello
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
Contributing

Contributions are welcome. Please follow the standard workflow:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your branch
5. Submit a pull request
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
- License
This project is licensed under the MIT License.
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
- Author
  Saavi
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
