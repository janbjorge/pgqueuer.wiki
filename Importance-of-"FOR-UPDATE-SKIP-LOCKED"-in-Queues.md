# Managing Concurrency in Job Queues

The clause `FOR UPDATE SKIP LOCKED` is vital for efficiently handling concurrency in job queues. This feature allows multiple workers to fetch jobs from the queue concurrently without interfering with each other.

## How It Works
- Row Locking: FOR UPDATE locks the rows that are selected for update, preventing other transactions from modifying or deleting these rows.
- Skipping Locked Rows: SKIP LOCKED allows the query to skip over rows that are locked by other transactions, thus not blocking the current transaction.

## Advantages for PgQueuer
- Concurrency: Multiple workers can process different jobs in the queue without waiting for each other, maximizing throughput.
- Reliability: Ensures that no two workers process the same job simultaneously, preventing duplicate work.
- Performance: Minimizes waiting time for workers, as they only deal with jobs that are immediately available and not locked by others.