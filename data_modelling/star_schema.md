# Star Schema and Data Dictionary (AML Capstone)

## Step 1.3: Column-by-column Audit (Data Dictionary)

### Dataset
File name: AML transaction_data.csv

### Grain (what one row represents)
One row = one transaction initiated by a sender account to a receiver account at a specific timestamp, with metadata such as device, network, geo, and status.

### Data Dictionary
| Raw column name | Clean column name | Meaning | Example value | Data type we want | Cleaning needed? | Use in model? |
|---|---|---|---|---|---|---|
### transaction_id
| transaction_id | transaction_id | Unique ID for each transaction | e.g. TXN0001 | STRING | Check uniqueness, no cleaning expected | Yes |
### sender_account_id
| sender_account_id | sender_account_id | Account ID of the transaction initiator (sender) | e.g. ACC123 | STRING | Ensure no nulls; may later become dim_account | Yes |
### receiver_account_id
| receiver_account_id | receiver_account_id | Account ID receiving the transaction (receiver) | e.g. ACC987 | STRING | Ensure no nulls; useful for mule/shared receiver analysis later | Yes |
### transaction_amount
| transaction _amount | transaction_amount | Monetary value of the transaction | e.g. 250.00 | NUMERIC | Remove space in column name; cast to numeric; check for negative or null values | Yes |
### transaction_type
| transaction _type | transaction_type | Category of the transaction (e.g., transfer, withdrawal) | e.g. Transfer | STRING | Remove space in column name; standardise casing and spelling of values | Yes (will become dimension) |
### timestamp
| timestamp | timestamp | Date and time the transaction occurred | e.g. 17/01/2025 10:14 | TIMESTAMP | Parse UK date format correctly; convert from string to timestamp; check for nulls | Yes |
### transaction_status
| transaction_status | transaction_status | Outcome of the transaction (e.g., Success, Failed) | e.g. Success | STRING | Standardise casing; trim whitespace; check for unexpected values | Yes (will become dimension) |
### fraud_flag
| fraud_flag | fraud_flag | Label indicating whether the transaction was fraudulent | e.g. True | BOOLEAN | Convert from string to boolean; standardise values; check for nulls | Yes (evaluation only, not used for feature creation) |
### pin_code
| pin_code | pin_code | Sensitive authentication data (PIN) | e.g. 1234 | STRING | Do not store in analytics model; exclude from staging/warehouse tables | No (excluded for security and ethics) |
### device_used
| device_used | device_used | Device/channel used to make the transaction | e.g. Mobile | STRING | Standardise values (case/spelling); trim whitespace; check for nulls | Yes (will become dim_device) |
### geo_lattitude
| geo_lattitude | geo_latitude | Latitude coordinate of transaction location | e.g. 51.5074 | FLOAT | Fix spelling in column name; cast to numeric; validate range (-90 to 90) | Yes (location analysis) |
### geo_longitude
| geo_longitude | geo_longitude | Longitude coordinate of transaction location | e.g. -0.1278 | FLOAT | Cast to numeric; validate range (-180 to 180); check for nulls | Yes (location analysis) |
### network_slice_id
| network_slice_id | network_slice_id | Identifier of the network segment/environment used for the transaction | e.g. NS1 or 1 | STRING | Standardise formatting; check for nulls or unexpected values | Yes (will become dim_network_slice) |
### latency_ms
| latency_ms | latency_ms | Network latency during the transaction (milliseconds) | e.g. 120 | INT | Cast to integer; check for nulls; validate non-negative values | Yes (optional anomaly context) |
### slice_bandwidth_mbps
| slice_bandwidth_mbps | slice_bandwidth_mbps | Network slice bandwidth capacity (Mbps) | e.g. 50 | INT | Cast to integer; check for nulls; validate non-negative values; investigate zeros | Yes (optional anomaly context) |
## Dimension Candidates (what becomes dimension tables)
Based on the column audit, these fields are good variables for dimension tables:

- dim_device: device_used
- dim_transaction_type: transaction_type
- dim_status: transaction_status
- dim_network_slice: network_slice_id

Location fields (geo_latitude, geo_longitude) may later support a dim_location if we bucket locations into areas/regions, but for now they remain as attributes for location analysis.

## Initial Star Schema Draft (first pass)

### Fact table: fact_transactions (one row per transaction)
Proposed columns:
- transaction_id (PK)
- sender_account_id
- receiver_account_id
- timestamp
- transaction_amount
- transaction_type_id (FK)
- transaction_status_id (FK)
- device_type_id (FK)
- network_slice_id (FK)  ← may later become network_slice_key_id if we build a dim_network_slice
- geo_latitude
- geo_longitude
- latency_ms
- slice_bandwidth_mbps
- fraud_flag (evaluation only)

Excluded:
- pin_code

### Dimension table: dim_device
- device_type_id (PK)
- device_used

### Dimension table: dim_transaction_type
- transaction_type_id (PK)
- transaction_type

### Dimension table: dim_status
- transaction_status_id (PK)
- transaction_status

### Dimension table: dim_network_slice
- network_slice_id (PK)

## Alert Reason Codes (human-readable explanations)

When we generate alerts, each alert will include one or more reason codes so investigators can understand the flag quickly.

Proposed reason codes:
- RC01_VELOCITY_10MIN: Many transactions in a short 10-minute window
- RC02_STRUCTURING_NEAR_THRESHOLD: Many smaller transactions whose total approaches a reporting threshold
- RC03_ROUND_AMOUNT_PATTERN: Repeated round-number transactions (e.g., 100, 200, 500) within a short time
- RC04_RAPID_REVERSALS_OR_FAILURES: High number of failed transactions in a short time (possible testing behaviour)
- RC05_GEO_ANOMALY: Unusual location pattern (optional, depends on data quality)
