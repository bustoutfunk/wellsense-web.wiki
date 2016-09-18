Create/Rebuild tables (prior to running server):
```
$ NODE_ENV=development node server/create_tables
$ gulp
```

Note: This will erase all the data in the tables
Destroy tables
```
$ NODE_ENV=development node server/drop_tables
```