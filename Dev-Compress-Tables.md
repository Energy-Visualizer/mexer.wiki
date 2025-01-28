# Table Compression

Mexer stores a fair amount of data, and to help lower storage needs, Mexer compresses its data based on the version of the dataset the data belong to. Some datasets will share data, thus that row need not be repeated in its table. Instead, using a `from_version` and `to_version` column setup, to `to_version` can simply be incremented when data for a new table is added.

## Setup

The SQL script to setup this function is `Compress-Table.sql`. By running it once, it will put a procedure onto the PostgreSQL database, which can then be run at any point. The script is not necessary after the procedure has been installed.

## Running

To run the procedure, use `CALL compress('<table name>', '<version from column name>', '<version to column name>')`.

Example: `CALL compress('PSUT', 'ValidFromVersion', 'ValidToVersion');`

## Details

- To prevent race conditions, when `compress()` is invoked,  it locks the targeted table. When `compress()` has finished running, the lock will be lifted. Any other connections to the table while it is locked will be forced to wait until the table is unlocked.
- If `compress()` fails for any reason, any work done will be reverted, returning the targeted table to its state before the call.