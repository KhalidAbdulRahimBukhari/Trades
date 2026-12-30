# Trade processing dashboard

A React dashboard backed by a Java 17 and Spring Boot REST API. Users can record a trade, filter by settlement status and review trading volume. Spring Data JPA stores the records in PostgreSQL.

[Trade controller](backend/src/main/java/com/trade/system/controller/TradeController.java) · [Service logic](backend/src/main/java/com/trade/system/service/TradeService.java) · [React client](frontend/src/api/tradeApi.js)

## Follow a trade

A trade for 100 units at 50 per unit starts as `PENDING` and contributes 5,000 to total volume. Settling the trade changes its status to `SETTLED`. The report still counts one trade and 5,000 in volume. It sums quantity times price across all trades, regardless of status.

When a user selects **Settle**, the [React hook](frontend/src/hooks/useTrades.js) updates the row immediately and saves the previous trade. If the API call fails, it restores the original row. The [table](frontend/src/components/TradeList.jsx) disables the button while the request is in flight.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/trades` | Create a pending trade. Quantity and price must be positive. |
| GET | `/api/trades` | List trades. |
| POST | `/api/trades/{id}/settle` | Mark the specified trade as settled. |
| GET | `/api/trades/report` | Return the trade count and total volume. |

## Run the API locally

Use Java 17 and a local PostgreSQL database. The backend includes the Maven wrapper.

1. Create an empty local database named `tradedb` and a local user with permission to create tables there.
2. In your shell or IDE, explicitly set `SPRING_DATASOURCE_URL` to `jdbc:postgresql://localhost:5432/tradedb`. Set `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` to the local account values. Keep those values out of Git.
3. From the repository root, run the following in a POSIX shell. On Windows, run `mvnw.cmd spring-boot:run` from the backend folder.

```bash
cd backend
sh mvnw spring-boot:run
```

With the local API running, use a second terminal to create a sample trade and read the report.

```bash
curl -X POST http://localhost:8080/api/trades \
  -H 'Content-Type: application/json' \
  -d '{"product":"Electricity","quantity":100,"price":50}'

curl http://localhost:8080/api/trades/report
```

## Run the dashboard locally

Use Node.js 22 with npm. Create an untracked `frontend/.env.local` containing the line below. The client adds `/trades` to this base URL.

```dotenv
VITE_API_URL=http://localhost:8080/api
```

For local browser requests, add the development origin `http://localhost:5173` to your local copy of [CorsConfig.java](backend/src/main/java/com/trade/system/config/CorsConfig.java) and restart the API. The checked-in configuration allows the deployed frontend origin. The API example above works independently of the browser.

From a new terminal at the repository root, run the following.

```bash
cd frontend
npm ci
npm run dev
```

Open the URL Vite prints. If the page cannot load trades, check the API response, the base URL and the allowed origin. The current startup message also appears when the request fails for other reasons.
