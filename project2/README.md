# SC3020 Project 2

Project 2 converts standard SQL queries into an equivalent Pipe-Syntax format by leveraging the PostgreSQL Query Execution Plan (QEP):

```sql
SELECT
    l_returnflag,
    l_linestatus,
    SUM(l_quantity) AS sum_qty,
    SUM(l_extendedprice) AS sum_base_price,
    SUM(l_extendedprice * (1 - l_discount)) AS sum_disc_price,
    SUM(l_extendedprice * (1 - l_discount) * (1 + l_tax)) AS sum_charge,
    AVG(l_quantity) AS avg_qty,
    AVG(l_extendedprice) AS avg_price,
    AVG(l_discount) AS avg_disc,
    COUNT(*) AS count_order
FROM
    lineitem
WHERE
    l_shipdate <= DATE '1998-12-01' - INTERVAL '108' DAY
GROUP BY
    l_returnflag,
    l_linestatus
ORDER BY
    l_returnflag,
    l_linestatus
LIMIT 1;
```

Pipe-Syntax SQL generated is similar to Google's [ZettaSQL](https://github.com/google/zetasql/):

```sql
FROM `lineitem` AS `lineitem`
|> WHERE (lineitem.l_shipdate <= CAST('1998-08-15 00:00:00' AS DATETIME))
|> SELECT l_orderkey, l_partkey, l_suppkey, l_linenumber, l_quantity, l_extendedprice, l_discount, l_tax, l_returnflag, l_linestatus, l_shipdate, l_commitdate, l_receiptdate, l_shipinstruct, l_shipmode, l_comment
-- cost: 196573.76
|> AGGREGATE SUM(l_quantity), SUM(l_extendedprice), SUM((l_extendedprice * (CAST('1' AS NUMERIC) - l_discount))), SUM(((l_extendedprice * (CAST('1' AS NUMERIC) - l_discount)) * (CAST('1' AS NUMERIC) + l_tax))), AVG(l_quantity), AVG(l_extendedprice), AVG(l_discount), COUNT(*) GROUP BY lineitem.l_returnflag, lineitem.l_linestatus
-- cost: 402237.18
|> SELECT l_returnflag, l_linestatus, (SUM(l_quantity)), (SUM(l_extendedprice)), (SUM((l_extendedprice * (CAST('1' AS NUMERIC) - l_discount)))), (SUM(((l_extendedprice * (CAST('1' AS NUMERIC) - l_discount)) * (CAST('1' AS NUMERIC) + l_tax)))), (AVG(l_quantity)), (AVG(l_extendedprice)), (AVG(l_discount)), (COUNT(*))
|> ORDER BY lineitem.l_returnflag, lineitem.l_linestatus
-- cost: 402237.23
|> LIMIT 1
|> SELECT l_returnflag, l_linestatus, (SUM(l_quantity)), (SUM(l_extendedprice)), (SUM((l_extendedprice * (CAST('1' AS NUMERIC) - l_discount)))), (SUM(((l_extendedprice * (CAST('1' AS NUMERIC) - l_discount)) * (CAST('1' AS NUMERIC) + l_tax)))), (AVG(l_quantity)), (AVG(l_extendedprice)), (AVG(l_discount)), (COUNT(*))
-- cost: 402237.22
```

## Project Structure

This project consists of four main Python files:

- **interface.py**: Contains the code for the GUI.
- **pipesyntax.py**: Responsible for generating the pipe-syntax version of a query.
- **preprocessing.py**: Handles input reading and any preprocessing necessary for the algorithm.
- **project.py**: The main entry point that orchestrates the necessary functions from the other three files.

## Setup

### Postgres with TPC-H

Start PostgreSQL database configured with TPC-H data using Docker Compose for development:

1. Ensure **Docker** and **Docker Compose** are installed.
2. Define `POSTGRES_PASSWORD` in a `.env` file or export it as an environment variable.
3. Start the database with:

   ```bash
   docker-compose up
   ```

   > **Note:** On first startup, the database container will take additional time to download and load the TPC-H dataset.
   > Look for `database system is ready to accept connections` line in the database's log to signal that load of TPC-H is complete.

4. Connect using `psql` or any PostgreSQL client with:
   - **Host:** `localhost`
   - **Port:** `5432`
   - **User:** `postgres`
   - **Password:** `${POSTGRES_PASSWORD}`

### Project Setup

Ensure you have Python installed. Clone the repository and install the dependencies:

```sh
pip install -r requirements.txt
```

## Usage

To run the project, execute:

```sh
python project.py
```

## Contributing

Before committing, run the following checks:

### Code Formatting

To format the code:

```sh
black .
isort .
```

### Code Linting

```sh
black --check .
isort --check .
ruff check
```

### Testing

Run tests using:

```sh
pytest
```
