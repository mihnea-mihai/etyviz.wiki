# Local install

Navigate to the cloned repository's home directory and run

```bash
source initdb.sh
```

Make sure you understand what the file does before running it.

# Server deployment
## On the main machine
Dump everything using `pg_dump`

Here we take advantage of the fact that the intermediate tables used in the generation are unlogged, so we can easily exclude them from the data dump.

```bash
pg_dump etyviz --format=c --verbose --no-unlogged-table-data > sql/dump/etyviz.dump
```

It might be wise to rename the file by adding version.

## On the server
Simply restore the whole file with `pg_restore`.

```bash
pg_restore etyviz.dump --create --clean --if-exists --no-owner
```