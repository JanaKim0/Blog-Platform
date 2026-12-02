# Blog Platform

A blogging website. Users can write articles, save drafts, add a cover image, and sort articles by category and tag. They can also read other people's posts, leave comments and likes, follow authors and see a feed of the authors they follow.

## How to run

You need Java 17+, Node.js 20+ and PostgreSQL 14+. If you don't want to install PostgreSQL, the backend can run on the built-in H2 database.

Create the database once:

```bash
psql -U postgres -h localhost -c "CREATE ROLE blog LOGIN PASSWORD 'blog';" -c "CREATE DATABASE blogplatform OWNER blog;"
```

Start the backend (port 8080):

```bash
cd backend
./mvnw spring-boot:run
```

On Windows use `mvnw.cmd` instead of `./mvnw`. To run without PostgreSQL, add `-Dspring-boot.run.profiles=h2`. To fill an empty database with demo data, add `-Dspring-boot.run.arguments=--app.demo-data=true`. The demo users are nora, mira and lena, and the password for all three is demo-password.

Start the frontend (port 4200):

```bash
cd frontend
npm install
npm start
```

Then open http://localhost:4200.

Tests: `./mvnw test` in backend and `npm test` in frontend.

## Architecture

The project has two parts: an Angular frontend and a Spring Boot backend. They talk over a REST API.

The backend is split into layers: controllers (web), business logic (service), database access (repository) and entities (domain). Login uses JWT. After a user logs in, the frontend sends the token with every request, so the server does not keep sessions. Passwords are hashed with BCrypt.

Data is stored in PostgreSQL. The tables and the reasons behind them are described in docs/DATABASE.md.

The frontend is organized into core (services, guards, the interceptor that adds the token), pages (one folder per page), layout and shared components. While developing, Angular forwards /api requests to the backend, so the browser only works with one address.

This was a self-study project. I used Claude (AI) as a helper for learning and debugging.
