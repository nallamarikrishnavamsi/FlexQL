# FlexQL

A lightweight, disk-persistent SQL database engine implemented in C++17. FlexQL combines a custom storage engine, B+ Tree indexing, LRU caching, SQL query processing, and TCP-based client-server communication.

## Features

- SQL operations: CREATE TABLE, INSERT, SELECT and DELETE.
- Query filtering using WHERE and sorting using ORDER BY.
- Hash-based joins between tables.
- B+ Tree indexing for primary-key lookups and range queries.
- Page-based persistent storage and binary record serialization.
- LRU buffer pool with dirty-page tracking and pin counting.
- Batch insertion with reduced locking overhead.
- Multithreaded client handling using TCP sockets.
- Record expiration timestamp support through EXPIRES_AT.
- Interactive command-line SQL client.
- Benchmark and unit-testing utilities.

## Architecture

```text
SQL Client
    |
TCP Server
    |
Lexer and Parser
    |
Abstract Syntax Tree
    |
Query Executor
    |
Storage Engine
    |
    +-- Catalog Manager
    +-- B+ Tree Index
    +-- LRU Buffer Pool
    +-- Record Serializer
    +-- Disk Pager
    |
Persistent Storage
```

## Project Structure

```text
FlexQL/
├── include/
│   ├── cache/
│   ├── common/
│   ├── index/
│   ├── network/
│   ├── parser/
│   ├── query/
│   └── storage/
├── src/
│   ├── cache/
│   ├── client/
│   ├── index/
│   ├── parser/
│   ├── query/
│   ├── server/
│   └── storage/
├── tests/
├── Makefile
└── README.md
```

## Requirements

- Linux or Windows Subsystem for Linux (WSL)
- GCC with C++17 support
- GNU Make
- POSIX sockets and threading support

## Build

```bash
make
```

The build generates:

- `flexql-server`: Database server
- `flexql-client`: Interactive SQL client
- `libflexql.a`: Static client library
- `benchmark`: Benchmark executable

## Usage

Start the database server:

```bash
./flexql-server
```

Connect from another terminal:

```bash
./flexql-client 127.0.0.1 9000
```

## Example Queries

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL
);

INSERT INTO employees VALUES (1, 'Alice', 50000);
INSERT INTO employees VALUES (2, 'Bob', 60000);

SELECT * FROM employees;

SELECT * FROM employees WHERE id = 1;

SELECT * FROM employees ORDER BY salary DESC;

DELETE FROM employees WHERE id = 2;
```

## Testing

The test suite validates:

- Table creation and record insertion.
- Conditional filtering using WHERE.
- Sorting using ORDER BY.
- INNER JOIN operations.
- Empty result handling.
- Invalid column and table error handling.

Run ./benchmark --unit-test after starting the FlexQL server.

## Benchmarking

Start the FlexQL server before running:

```bash
./benchmark --unit-test
./benchmark
./benchmark 200000
```

Performance depends on hardware, workload, cache capacity and dataset size.

## Current Limitations

- Supports a subset of standard SQL.
- Expiration timestamps are stored but automatic expiration filtering is not implemented.
- Full ACID transaction guarantees are not established.
- The interactive client does not currently implement the `.tables` command.
