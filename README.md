# Pathology Mini-Module

A simple **Pathology Lab Mini-Module** built with **Spring Boot**, **JPA**, **MySQL**, and **Angular**.

## Tech Stack
- **Backend:** Java 17, Spring Boot, Spring Data JPA, MySQL
- **Frontend:** Angular (3 screens: Test Master, Test Orders, Result Entry)

## Setup & Run

### 1. Database (MySQL)
Create the database locally:
```sql
CREATE DATABASE IF NOT EXISTS pathology_db;
```
Config in `backend/src/main/resources/application.properties`:
- Port: `8080`
- Datasource: `jdbc:mysql://localhost:3306/pathology_db` (`root`, empty password)
- Tables (`lab_tests`, `test_orders`, `test_results`) are auto-created by JPA on startup.

### 2. Run Backend
```powershell
cd backend
.\mvnw.cmd spring-boot:run
```
Runs at `http://localhost:8080`.

### 3. Run Frontend
```powershell
cd frontend
npm install
npm start
```
Open `http://localhost:4200`.

## API Endpoints
- `POST /api/tests` — Add a pathology test
- `GET /api/tests?q=...` — List or search tests by name
- `POST /api/orders` — Create test order (auto-generates unique `ORD-YYYYMMDD-XXXX`)
- `GET /api/orders/today` — List today's orders
- `GET /api/orders` — List all orders
- `POST /api/results` — Enter result & mark order `COMPLETED`
- `GET /api/results/order/{orderId}` — View completed result for an order

## Functional & Code Flow
1. **Test Master (`/tests`):** `TestsComponent` calls `PathologyApiService` -> `LabTestController` -> `LabTestService` -> `LabTestRepository` to save/search lab tests.
2. **Test Orders (`/orders`):** `OrdersComponent` submits patient details + selected test -> `TestOrderController` -> `TestOrderService` assigns a unique order number and saves `PENDING` order; displays today's orders.
3. **Result Entry (`/results`):** `ResultsComponent` submits result value + notes -> `TestResultController` -> `TestResultService` saves `TestResult` and marks `TestOrder` as `COMPLETED` inside `@Transactional`; report view supports **Print / Save PDF**.
