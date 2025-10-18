# ECI Shipments Service

A single-purpose Shipments microservice (FastAPI). It stores shipments in a MySQL database named `shipping_db` and can bootstrap its schema and data from CSV files.

## Repository layout

- `main.py` — FastAPI application exposing `/shipments` endpoints
- `db_utils.py` — helper to read `.env` and create MySQL connections
- `db_setup.py` — creates `shipping_db` and loads CSV data
- `requirements.txt` — Python dependencies
- `.env` — service environment (excluded from git)
- `csv_files/` — included sample CSV `Shipments.csv`
- `.gitignore` — ignores `.env`, pycache, etc.
- `README.md` — this file

## Overview

- Purpose: manage Shipments (create, list, fetch-by-id).
- DB: MySQL database `shipping_db` (created by `db_setup.py` if missing).
- CSV loader: `db_setup.py` will read CSVs and insert rows into tables.

## Requirements

- Python 3.10+
- MySQL server accessible with credentials in `.env`
- Install dependencies:

```bash
pip install -r requirements.txt
```

## Configuration

Edit the service-local `.env` file (already present in this folder). Typical variables:

- `DB_HOST` (default: 127.0.0.1)
- `DB_PORT` (default: 3306)
- `DB_USER` (default: root)
- `DB_PASSWORD` (change from the placeholder)
- `CSV_DIR` (optional: defaults to `./csv_files` in this folder)

db_utils.py loads the `.env` automatically from this service folder.

## Load CSVs into MySQL (bootstrap)

1. Ensure MySQL is running and `.env` contains valid credentials.
2. From this folder run:

```bash
python db_setup.py
```

This will:
- create `shipping_db` (if missing)
- create table `Shipments` (if missing)
- bulk-insert the CSV from the directory referenced by `CSV_DIR` (defaults to `./csv_files`)

If you want to use a different CSV location, set `CSV_DIR` in the `.env` or the environment before running.

## Run the API (development)

Start the app with uvicorn (default port 8001):

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8001
```

OpenAPI docs: `http://127.0.0.1:8001/docs`

## API Endpoints

Shipments

- `GET /shipments?limit={n}` — list shipments (default `limit=10`)
- `GET /shipments/{shipment_id}` — get shipment details
- `POST /shipments` — insert a new shipment (payload matches `Shipment` Pydantic model in `main.py`)
 - `PUT /shipments/{shipment_id}` — update a shipment (all fields supported)
 - `DELETE /shipments/{shipment_id}` — delete a shipment by id

## Examples

Minimal `POST /shipments` payload:

```json
{
	"shipment_id": 1,
	"order_id": 123,
	"carrier": "DHL",
	"status": "SHIPPED",
	"tracking_no": "TRACK123"
}
```

Example `PUT /shipments/{shipment_id}` payload:

```json
{
	"shipment_id": 1,
	"order_id": 123,
	"carrier": "UPS",
	"status": "IN_TRANSIT",
	"tracking_no": "NEWTRACK123",
	"shipped_at": "2025-01-01T12:00:00",
	"delivered_at": null
}
```

Endpoint examples (curl)

1) List shipments (GET /shipments)

```bash
curl "http://127.0.0.1:8001/shipments?limit=5"
```

Sample response (array):

```json
[
	{ "shipment_id": 1, "order_id": 128, "carrier": "DHL", "status": "DELIVERED", "tracking_no": "TRK6188", "shipped_at": "2023-09-25 09:07:12", "delivered_at": "2023-03-07 16:56:37" }
]
```

2) Get shipment by id (GET /shipments/{shipment_id})

```bash
curl "http://127.0.0.1:8001/shipments/1"
```

Sample response (object):

```json
{
	"shipment_id": 1,
	"order_id": 128,
	"carrier": "DHL",
	"status": "DELIVERED",
	"tracking_no": "TRK6188",
	"shipped_at": "2023-09-25 09:07:12",
	"delivered_at": "2023-03-07 16:56:37"
}
```

3) Create a new shipment (POST /shipments)

```bash
curl -X POST "http://127.0.0.1:8001/shipments" \
	-H "Content-Type: application/json" \
	-d '{"shipment_id": 1, "order_id": 123, "carrier": "DHL", "status":"SHIPPED", "tracking_no":"TRACK123" }'
```

Successful response:

```json
{ "message": "✅ Shipment inserted successfully" }
```

4) Update shipment (PUT /shipments/{shipment_id})

```bash
curl -X PUT "http://127.0.0.1:8001/shipments/1" \
	-H "Content-Type: application/json" \
	-d '{"shipment_id":1, "order_id":123, "carrier":"UPS", "status":"IN_TRANSIT", "tracking_no":"NEWTRACK123", "shipped_at":"2025-01-01T12:00:00", "delivered_at": null }'
```

Successful response:

```json
{ "message": "✅ Shipment updated successfully" }
```

5) Delete shipment (DELETE /shipments/{shipment_id})

```bash
curl -X DELETE "http://127.0.0.1:8001/shipments/1"
```

Successful response:

```json
{ "message": "🗑️ Shipment 1 deleted successfully" }
```

## Notes & Caveats

- CSV loading uses pandas and inserts rows directly; very large CSVs may take time.
- Primary keys (`shipment_id`) must be unique. Duplicate keys will produce DB errors.
- The service reads `.env` from the service folder — do not commit real secrets. `.gitignore` already excludes `.env`.
- Error responses include DB error messages to help debugging in development; avoid exposing such details in production.

## Teardown (drop) SQL

If you need to drop the table or the database during development, the SQL snippets are included as commented code inside `db_setup.py` under the comment "OPTIONAL: teardown SQL". Use them only when you intentionally want to remove data.

## Useful files

- `main.py` — API implementation
- `db_utils.py` — connection helper (loads `.env` in the service folder)
- `db_setup.py` — create/load schema and data; contains commented drop SQL
- `csv_files/` — Shipments sample CSV

## License

No license specified. Add a `LICENSE` file if you want to make this open source.
