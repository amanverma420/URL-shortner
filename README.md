# Premium URL Shortener & Analytics Platform

A complete full-stack web application designed for shortening long URLs and tracking click analytics. Built with **Spring Boot** on the backend and **React** with **Tailwind CSS** & **Material UI** on the frontend, featuring JWT-based authentication, interactive visual graphs, and responsive layout.

---

## 🏗️ Architecture Overview

The application follows a standard client-server architecture with secure API endpoints and token-based state management.

```mermaid
graph TD
    A[React Frontend App] -->|HTTPS REST Requests + JWT| B[Spring Boot REST API]
    B -->|JPA / Hibernate| C[(PostgreSQL Database)]
    D[Client / Browser] -->|Access Short URL /:shortUrl| B
    B -->|Logs ClickEvent & Redirects 302| D
```

---

## 🚀 Key Features

*   **Secure Authentication**: Role-based access control (RBAC) with JWT tokens. Registered users can create, manage, and view analytics of their shortened URLs.
*   **Dynamic URL Shortening**: Automatically generates unique short URL codes.
*   **Redirect Tracking**: High-performance redirect service (`302 Found`) that logs a `ClickEvent` with timestamps before forwarding the user.
*   **Comprehensive Click Analytics**: Grouped click counts by date, with custom date range filtering.
*   **Interactive Analytics Dashboard**: Visualizes traffic using Chart.js graphs inside a responsive dashboard layout.
*   **Clean & Responsive UI**: Built with Tailwind CSS and Material UI components for a premium design with smooth micro-animations.

---

## 📸 Application Screenshots

Here is a visual walk-through of the application features:

### 1. Landing Page
A modern, beautifully designed landing page with a call-to-action to manage links.
![Landing Page](images/landing_page.png)

### 2. User Registration
Secure registration form with standard email validation.
![Register Page](images/register_page.png)

### 3. User Login
Secure authentication using JWT.
![Login Page](images/login_page.png)

### 4. Interactive Dashboard
Dashboard showing the list of shortened URLs created by the authenticated user, with custom copy & analytics triggers.
![Dashboard View](images/dashboard_with_url.png)

### 5. URL Analytics (Interactive Chart)
In-depth analytics for each shortened link, displaying traffic volume over time in an interactive Chart.js bar graph.
![Analytics View](images/analytics_view.png)

---

## 🛠️ Technology Stack

### Backend
*   **Java 23** & **Spring Boot 3.4.0**
*   **Spring Data JPA** for ORM and persistence
*   **PostgreSQL** for production database storage
*   **Spring Security** & **JJWT (Java JWT)** for securing APIs
*   **Lombok** to reduce boilerplates
*   **Docker** for containerized deployments

### Frontend
*   **React 18** (Vite-based application)
*   **Material UI (MUI v6)** & **Tailwind CSS** for layout, theme, and styling
*   **React Router v7** for single-page application routing
*   **React Query** for server state sync & API caching
*   **Chart.js** & **React ChartJS 2** for rendering click trends
*   **Framer Motion** for sleek transitions and interactive micro-animations

---

## 📁 Repository Structure

*   [**url-shortener-sb**](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb): The Spring Boot backend codebase.
    *   [`src/main/java/com/url/shortener/controller`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/java/com/url/shortener/controller): Contains API controllers handling auth, redirecting, and URL mappings.
        *   [`AuthController.java`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/java/com/url/shortener/controller/AuthController.java): Registration and login endpoints.
        *   [`UrlMappingController.java`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/java/com/url/shortener/controller/UrlMappingController.java): Shortening, list view, and analytics data endpoint.
        *   [`RedirectController.java`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/java/com/url/shortener/controller/RedirectController.java): Handles redirection `GET /{shortUrl}` to original location.
    *   [`src/main/java/com/url/shortener/models`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/java/com/url/shortener/models): JPA database entities.
        *   [`User.java`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/java/com/url/shortener/models/User.java): Model for registration, logins, and roles.
        *   [`UrlMapping.java`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/java/com/url/shortener/models/UrlMapping.java): Main relationship representing mapped URLs.
        *   [`ClickEvent.java`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/java/com/url/shortener/models/ClickEvent.java): Entity recording timestamps of URL access events.
    *   [`src/main/java/com/url/shortener/security`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/java/com/url/shortener/security): Configuration of CORS, JWT Filter, BCrypt hashers, and request authorization rules.
        *   [`WebSecurityConfig.java`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/java/com/url/shortener/security/WebSecurityConfig.java)
    *   [`Dockerfile`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/Dockerfile): Docker configuration file for the multi-stage backend build.
*   [**url-shortener-react**](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-react): The Vite-based React client application.
    *   [`src/components`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-react/src/components): User interface pages and modular components.
        *   [`Dashboard`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-react/src/components/Dashboard): Dashboard widgets, lists, custom popup modals, and Chart.js integration ([`Graph.jsx`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-react/src/components/Dashboard/Graph.jsx)).
        *   [`LandingPage.jsx`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-react/src/components/LandingPage.jsx): Entry marketing page containing clean call-to-actions.
        *   [`LoginPage.jsx`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-react/src/components/LoginPage.jsx) / [`RegisterPage.jsx`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-react/src/components/RegisterPage.jsx): Standard form handlers with visual feedback toast alerts.
    *   [`src/AppRouter.jsx`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-react/src/AppRouter.jsx): Configures routes, toast context, layout wrappers.
    *   [`src/PrivateRoute.jsx`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-react/src/PrivateRoute.jsx): Guards dashboards/analytics pages against unauthenticated users.

---

## ⚙️ Environment Variables & Configs

### Backend Environment Configuration
Configure these keys in your system environment or IDE to inject into Spring's [`application.properties`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-sb/src/main/resources/application.properties):

| Key | Description | Example Value |
| :--- | :--- | :--- |
| `DATABASE_URL` | JDBC database endpoint | `jdbc:postgresql://localhost:5432/shortener` |
| `DATABASE_USERNAME` | DBMS user | `postgres` |
| `DATABASE_PASSWORD` | DBMS secret key | `password` |
| `DATABASE_DIALECT` | Hibernate dialect | `org.hibernate.dialect.PostgreSQLDialect` |
| `JWT_SECRET` | HS512 secret token for signins | *Secure long random string* |
| `FRONTEND_URL` | Client origin CORS allowance | `http://localhost:5173` |

### Frontend Environment Configuration
Create a `.env` file inside the [`url-shortener-react`](file:///c:/Users/amanv/Documents/Coding/Super%20set/Spring%20boot/url-shortener-project/url-shortener-react) directory:

```env
VITE_BACKEND_URL=http://localhost:8080
VITE_REACT_FRONT_END_URL=http://localhost:5173
VITE_REACT_SUBDOMAIN=http://url.localhost:5173
```

---

## 🛠️ Step-by-Step Setup Guide

### Running Backend Locally (Spring Boot)

1.  **Configure Database**: Install and run PostgreSQL, and create a database named `shortener`.
2.  **Navigate to Backend Directory**:
    ```bash
    cd url-shortener-sb
    ```
3.  **Set Environment Variables**: Inject the variables listed in the configuration section.
4.  **Run with Maven**:
    ```bash
    ./mvnw spring-boot:run
    ```
    The server launches on port `8080` by default.

### Running with Docker

You can package and execute the Spring Boot app instantly using Docker:
```bash
cd url-shortener-sb
docker build -t url-shortener-backend .
docker run -p 8080:8080 \
  -e DATABASE_URL=jdbc:postgresql://host.docker.internal:5432/shortener \
  -e DATABASE_USERNAME=postgres \
  -e DATABASE_PASSWORD=password \
  -e DATABASE_DIALECT=org.hibernate.dialect.PostgreSQLDialect \
  -e JWT_SECRET=mySuperSecretKeyThatIsAtLeast256BitsLongForHMACSHA256SigningPurpose \
  -e FRONTEND_URL=http://localhost:5173 \
  url-shortener-backend
```

### Running Frontend Locally (React)

1.  **Navigate to Frontend Directory**:
    ```bash
    cd url-shortener-react
    ```
2.  **Install Dependencies**:
    ```bash
    npm install
    ```
3.  **Configure `.env`**: Make sure `VITE_BACKEND_URL` points to your Spring Boot API.
4.  **Run Development Server**:
    ```bash
    npm run dev
    ```
    The client starts on `http://localhost:5173`.

---

## 📡 API Endpoints Specification

### 🔑 Authentication API (`/api/auth`)
*   `POST /public/register`: Registers a new user.
    *   **Body**: `{"username": "johndoe", "email": "john@example.com", "password": "password123"}`
*   `POST /public/login`: Login and retrieve JWT.
    *   **Body**: `{"username": "johndoe", "password": "password123"}`
    *   **Response**: Authentication token and user payload.

### 🔗 URL Mappings & Analytics (`/api/urls`) - *Requires Bearer JWT Authorization Header*
*   `POST /shorten`: Creates a shortened URL.
    *   **Body**: `{"originalUrl": "https://wikipedia.org"}`
*   `GET /myurls`: Fetches a list of all URLs shortened by the authenticated user.
*   `GET /analytics/{shortUrl}?startDate={isoDateTime}&endDate={isoDateTime}`: Returns a list of individual click events.
*   `GET /totalClicks?startDate={isoDate}&endDate={isoDate}`: Returns aggregated clicks by date for graph rendering.

### 🌐 Redirection Router (Public)
*   `GET /{shortUrl}`: Resolves the shortened code, logs a Click Event, and redirects the requester with a 302 headers code.
