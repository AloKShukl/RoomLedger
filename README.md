# RoomLedger

**[Try RoomLedger live](https://roomledger-app.pages.dev/)** · [Run locally](#run-locally) · [API](#api)

RoomLedger helps roommates split shared bills and settle up at the end of each month. Each person records what they paid. The app works out everyone's share and suggests who should pay whom.

## How it works

1. Create a room, add roommates and share the invite link privately.
2. Record a bill with its payer and participants. For older expenses, select **Bulk add**, choose the month and paste up to 500 rows from Notes or Excel.
3. Review the monthly balances, copy the settlement summary or download the CSV.

For example, if A pays ₹1,200 for groceries and B pays ₹600 for electricity, split equally among A, B and C, each share is ₹600. **C owes A ₹600** and B is settled.

### Bulk entry format

Use the exact roommate names. Each line contains day, item, rupee amount and payer. Tabs and commas are supported. Select the roommates who share the batch before saving.

```text
5, Groceries, 1200, A
12, Electricity, 600, B
```

## Architecture

| Component | Implementation |
| --- | --- |
| Interface | React, Vite, Lucide and CSS |
| Java backend | Java 17, Spring Boot REST API, local JSON persistence |
| Live deployment | Cloudflare Pages forwards requests to a Worker with a D1 database |
| Calculations | Integer paise, deterministic rounding and separate monthly balances |

The two backends use separate storage. Running locally will not access the hosted rooms. The app suggests payments and does not move money.

**Privacy** — Anyone with a room link can read and edit its ledger. Share only the public homepage in posts and keep invite links private. Avoid storing bank details.

## Run locally

Prerequisites: Node.js 22.13+, Java 17+, Maven 3.9+.
On macOS, if Maven is missing: `brew install maven`.

Terminal 1:
```sh
cd backend
mvn spring-boot:run
```
Terminal 2 (from the project root):
```sh
npm ci
npm run dev
```
Open http://localhost:5173. Vite proxies /api to Spring Boot on port 8080. Follow the create/join room workflow above. Java stores each cloud room as an atomic JSON record in backend/data (configurable via ROOMLEDGER_DATA). All users must connect to the same server. Do not deploy multiple Java instances against one local JSON directory.

### Docker: one service containing both Java and React
```sh
docker build -t roomledger .
docker run --rm -p 8080:8080 -v roomledger-data:/data --name roomledger roomledger
```
Open http://localhost:8080. To host the Java variant, use a Java/Docker-capable HTTPS service and a persistent disk mounted at /data. The same-origin frontend and API are bundled in the Spring Boot JAR. This source also supports separate static frontend deployments using `VITE_API_URL=https://your-backend-host npm run build:react` and `ROOMLEDGER_FRONTEND_ORIGIN` configured to the frontend origin.

## API
- POST /api/rooms — create room {name}
- POST /api/rooms/import — migrate an existing notebook {name,members,expenses}
- GET /api/rooms/{id} — retrieve room
- PATCH /api/rooms/{id} — rename room
- POST /api/rooms/{id}/members — add member
- PATCH /api/rooms/{id}/members/{memberId} — rename member
- POST /api/rooms/{id}/expenses — add expense
- POST /api/rooms/{id}/expenses/batch — save up to 500 entries in one request, with body `{"items":[...]}`
- PUT /api/rooms/{id}/expenses/{expenseId} — edit expense
- DELETE /api/rooms/{id}/expenses/{expenseId} — delete expense
- GET /api/rooms/{id}/report?month=YYYY-MM — monthly summary, balances, proposed transfers

## Run tests
```sh
npm ci
npm test
npm run build
cd backend
mvn test
```
The Node test suite uses Node 22.13+ built-in SQLite for the hosted API tests. It checks simultaneous edits, room isolation, import, expense CRUD, split math, and month filtering. The Java Maven tests cover the settlement calculation and persistence. The Java test suite must be run in a JDK/Maven environment.

## Source directories
- src/ — React UI, API client, ledger calculator
- backend/ — Java Spring Boot REST API, storage service, tests
- worker/ — hosted API, tests and HTTP entrypoint
- drizzle/ — cloud database migration
- scripts/ — hosted build
- Dockerfile — single-container Java+React build

## Author

Alok Shukla · [Live project](https://roomledger-app.pages.dev/)
