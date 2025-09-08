**SQL ETL Pipeline Simulation**

 Objective: Simulate ETL (Extract, Transform, Load) using SQL.

 Mini Guide:
 1.Import raw data (CSV) into staging tables.
 2.Clean data (remove duplicates, nulls).
 3.Transform and move to production tables.
 4.Create audit table for tracking insert logs.
 5.Automate cleanup using triggers.
 6.Export final tables and documentation.

 Deliverables:
 SQL scripts, ETL logs, cleaned production tables

 Queries:

-- Table creation------

---Creating Customer staging table


CREATE TABLE customer_stg(
    customer_id INTEGER PRIMARY KEY,
    customer_name TEXT,
    email TEXT,
    location TEXT
);

-- Creating Customer table

CREATE TABLE customer (
    customer_id INTEGER PRIMARY KEY,
    customer_name TEXT,
    email TEXT,
    location TEXT
);

-- Product Table

CREATE TABLE product (
    product_id TEXT PRIMARY KEY,
    product_name TEXT,
    category TEXT,
    unit_price NUMERIC(10,2)
);

-- Staging table

CREATE TABLE staging_sales (
    transaction_id INTEGER,
    customer_id INTEGER,
    product_id TEXT,
    quantity INTEGER,
    price NUMERIC(10,2),
    transaction_date DATE,
	customer_name TEXT,
    email TEXT,
    location TEXT
);

-- Cleaning Table

CREATE TABLE cleaned_sales (
   transaction_id INTEGER,
    customer_id INTEGER,
    product_id TEXT,
    quantity INTEGER,
    price NUMERIC(10,2),
    transaction_date DATE,
	customer_name TEXT,
    email TEXT,
    location TEXT
);

-- Final table 

CREATE TABLE production_sales (
    transaction_id INTEGER PRIMARY KEY,
    customer_id INTEGER REFERENCES customer(customer_id),
    product_id TEXT REFERENCES product(product_id),
    quantity INTEGER,
    price NUMERIC(10,2),
    total_amount NUMERIC(10,2),
    transaction_date DATE
);

-- To find the inserting records in the table.

CREATE TABLE audit_log (
    log_id SERIAL PRIMARY KEY,
    inserted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    row_count INTEGER
);

---------------------------------------------------------------------------
---------------------------------------------------------------------------
--Productuion table is static

INSERT INTO product (product_id, product_name, category, unit_price)
VALUES
  ('P01', 'Laptop', 'Electronics', 20.5),
  ('P02', 'Headphones', 'Electronics', 10.0),
  ('P03', 'Mouse', 'Accessories', 15.0),
  ('P04', 'Keyboard', 'Accessories', 18.0),
  ('P05', 'Monitor', 'Electronics', 25.0),
  ('P06', 'Webcam', 'Accessories', 20.0);

------------------------------------------------------------------------
------------------------------------------------------------------------

--Before loading the file. 

TRUNCATE TABLE staging_sales, customer_stg, cleaned_sales
RESTART IDENTITY CASCADE;

-------------------------------------------------------------------------
-------------------------------------------------------------------------

-- Loading data to the tables.

INSERT INTO cleaned_sales (
    transaction_id, customer_id, product_id, quantity, price, transaction_date,
    customer_name, email, location
)
SELECT DISTINCT
    transaction_id, customer_id, product_id, quantity, price, transaction_date,
    customer_name, email, location
FROM staging_sales
WHERE
    transaction_id IS NOT NULL
    AND customer_id IS NOT NULL
    AND product_id IS NOT NULL
    AND quantity > 0
    AND price >= 0
    AND transaction_date IS NOT NULL
    AND customer_name IS NOT NULL AND customer_name <> ''
    AND email IS NOT NULL AND email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'
    AND location IS NOT NULL AND location <> '';


-----loading to the customer table

INSERT INTO customer_stg (customer_id, customer_name, email, location)
SELECT DISTINCT customer_id, customer_name, email, location
FROM cleaned_sales
WHERE customer_id IS NOT NULL;

--- loading data from customer stg to customer

INSERT INTO customer (customer_id, customer_name, email, location)
SELECT DISTINCT customer_id, customer_name, email, location
FROM customer_stg
WHERE customer_id IS NOT NULL;

----loading to product table

INSERT INTO production_sales (
    transaction_id, customer_id, product_id, quantity, price, total_amount, transaction_date
)
SELECT DISTINCT
    transaction_id,
    customer_id,
    product_id,
    quantity,
    price,
    quantity * price AS total_amount,
    transaction_date
FROM cleaned_sales;

--- Trigger the audit table

CREATE OR REPLACE FUNCTION audit_production_sales()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO audit_log (row_count)
  SELECT COUNT(*) FROM production_sales;
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_insert
AFTER INSERT ON production_sales
FOR EACH STATEMENT
EXECUTE FUNCTION audit_production_sales();

___________________________________________________________________________
___________________________________________________________________________
Select * from staging_sales;

select * from cleaned_sales;

Select * from customer_stg;

Select * from customer;

Select * from product;

Select * from production_sales;

SELECT * FROM audit_log;



