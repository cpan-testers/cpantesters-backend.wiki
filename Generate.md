# Generate

This process generates the test summary from the test report document. It reads from the Amazon SimpleDB Metabase, caches the test report document in the `metabase` table, collects the stats it needs, and writes to the `cpanstats` table.

## Diagnostics

1) Check the logs in `/media/backend/cpantesters/generate/logs`.
2) Make sure the process is running
    * If it is not, check that there isn't a stale `cpanstats-web*.lock` file for an `autorun-web*.sh` script that is not running

## Operations

XXX Document how to rebuild things here. I don't yet know how to do that...