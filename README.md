# Polymarket Data Collector

A Python service that discovers Polymarket CLOB markets and stores midpoint prices in PostgreSQL. The collector uses public CLOB endpoints and does not require an API key.

## Collection flow

1. At startup, `MarketDiscoveryService` paginates through the CLOB markets endpoint and upserts metadata for each outcome token into `markets`.
2. The recurring collector requests markets from the CLOB sampling-markets endpoint, keeps markets marked active and not closed, requests token midpoints in batches, and inserts the returned prices into `market_prices`.
3. A collection failure is logged. The main loop waits for the configured interval and then tries again.

The entry point is `python -m src.main`. It does not run `HistoricalCollector`. That class has a separate `backfill_all_markets()` method that can save one current midpoint snapshot for each market token when called by application code. It does not retrieve historical price candles.

## Inputs and configuration

Market and price data come from the public Polymarket CLOB API. PostgreSQL is the required writable output store. Settings are read from environment variables or a `.env` file in the working directory; names are case-insensitive.

| Setting | Default | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Required | PostgreSQL connection string. |
| `COLLECTION_INTERVAL_SECONDS` | `60` | Seconds between midpoint collection passes. |
| `BATCH_SIZE` | `100` | Token requests per midpoint API batch. |
| `MAX_CONCURRENT_REQUESTS` | `10` | Maximum concurrent batch requests. |
| `LOG_LEVEL` | `INFO` | Python logging level. |

For example, a local PostgreSQL connection can be configured in `.env` as:

```dotenv
DATABASE_URL=postgresql://polymarket:replace-with-a-password@127.0.0.1:5432/polymarket_data
COLLECTION_INTERVAL_SECONDS=60
BATCH_SIZE=100
MAX_CONCURRENT_REQUESTS=10
LOG_LEVEL=INFO
```

URL-encode special characters in the database username or password. The application converts a `postgresql://` URL to the async PostgreSQL driver form when it creates the SQLAlchemy engine.

## Run with Docker Compose

From the repository root, create an untracked `.env` file and set a strong, URL-safe database password. Compose uses `DATABASE_PASSWORD` to configure PostgreSQL and interpolates it into the collector's `DATABASE_URL` without URL-encoding. Do not rely on the development fallback in `docker-compose.yml` for a shared or exposed database.

```dotenv
DATABASE_PASSWORD=replace-with-a-strong-password
COLLECTION_INTERVAL_SECONDS=60
BATCH_SIZE=100
MAX_CONCURRENT_REQUESTS=10
LOG_LEVEL=INFO
```

Start PostgreSQL and the collector:

```bash
docker compose up --build -d
docker compose logs -f collector
```

The collector image applies Alembic migrations before starting the service. PostgreSQL is published on local port `5432`; database files persist in the `postgres_data` named volume. `docker compose down` stops the services without removing that volume. `docker compose down -v` deletes the volume and its data.

## Run the collector on the host

Use an existing PostgreSQL database, set `DATABASE_URL` and any desired collection settings in `.env`, then install and start the application:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
alembic upgrade head
python -m src.main
```

The project requires Python 3.9 or later. The install includes the Polymarket exchange adapter declared in `pyproject.toml`. Press `Ctrl+C` to stop the collector.

The `terraform/` directory is an optional AWS PostgreSQL provisioner. It creates billable EC2 and networking resources, restricts SSH and PostgreSQL ingress to the detected public IP, and writes a generated SSH private key locally. Review the Terraform configuration before applying it, and keep its state and generated key private. To provision it, provide AWS credentials and run:

```bash
cd terraform
terraform init
terraform apply -var='database_password=replace-with-a-strong-url-safe-password'
```

Set the resulting PostgreSQL connection string as `DATABASE_URL` for a host-installed collector.

## PostgreSQL output

The collector writes to two tables created by the Alembic migrations:

- `markets`: one row per outcome token. Columns include `token_id` (primary key), `condition_id`, `question`, `outcome`, `active`, `closed`, and creation/update timestamps.
- `market_prices`: one row per token and collection timestamp. Columns include `id`, `token_id` (foreign key to `markets.token_id`), `price` (midpoint stored as `NUMERIC(18,16)`), `timestamp` (Unix seconds), and `collected_at` (database timestamp).

A unique constraint on `(token_id, timestamp)` prevents duplicate samples at the same timestamp. Inserts use conflict handling that leaves an existing row unchanged. The service writes database rows and logs; it does not produce CSV or JSON export files.

Example queries:

```sql
-- Most recent samples for active markets
SELECT m.question, m.outcome, p.price, p.timestamp, p.collected_at
FROM market_prices AS p
JOIN markets AS m ON m.token_id = p.token_id
WHERE m.active IS TRUE AND m.closed IS FALSE
ORDER BY p.timestamp DESC
LIMIT 100;

-- Price history for one outcome token
SELECT timestamp, price, collected_at
FROM market_prices
WHERE token_id = 'YOUR_TOKEN_ID'
ORDER BY timestamp;

-- 24-hour price range by token
SELECT token_id, MIN(price) AS min_price, MAX(price) AS max_price,
       AVG(price) AS avg_price, COUNT(*) AS data_points
FROM market_prices
WHERE timestamp >= EXTRACT(EPOCH FROM NOW() - INTERVAL '24 hours')::bigint
GROUP BY token_id;
```

## Migrations and troubleshooting

For a host-installed collector, apply schema changes with:

```bash
alembic upgrade head
```

For Compose, inspect service status and logs with:

```bash
docker compose ps
docker compose logs postgres
docker compose logs collector
```

The script-style tests in `tests/` include live API checks. They need network access to Polymarket and are separate from the long-running collector. For example:

```bash
python tests/test_api_only.py
python tests/test_working_prices.py
```

## References

- [Polymarket CLOB API](https://docs.polymarket.com/)
- [Exchange adapter used by this project](https://github.com/sskys18/exchange-adapter)
