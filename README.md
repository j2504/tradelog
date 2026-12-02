#TradeLog
TradeLog is a full-stack trading journal that lets traders record their trades, allows users to import screenshots
and csv files of trades where the information can be pulled or manually entered, and see performance statistics such as win rate, profit 
factor, and drawdown.

##Tech Stack
- **Backend:** Java 21, Spring Boot 3, Spring Data JPA, Spring Security (JWT)
- **Frontend:** React + TypeScript (Vite) 
- **Testing:**  JUnit 5, Mockito, Testcontainers
- **DevOps/ Cloud:** Docker, GitHub Actions, AWS (RDS, EC2/ECS, S3, CloudFront)

#Planned Features
- [] REST API to create, view, update, and delete trades
- [] Input validation and consistent error responses
- [] Performance stats: win rate, profit tracker, expectancy, max drawdown
- [] Import trades from broker CSV files
- [] User accounts with JWT authentication
- [] React dashboard
- [] Store imported CSV files in S3 and host the frontend on S3 + CloudFront
- [] Docker setup and CI pipeline
- [] Deployment to AWS

##Status
In progress. Currently building: project setup and first API endpoint
