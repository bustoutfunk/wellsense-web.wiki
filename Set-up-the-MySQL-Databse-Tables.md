## Create/Rebuild tables (prior to running server):
```
$ NODE_ENV=development node server/create_tables
$ gulp
```

## Destroy tables
Note: This will erase all the data in the tables
```
$ NODE_ENV=development node server/drop_tables
```

## Copy data from old tables to new ones (example):
```
INSERT INTO testdb.wells SELECT * FROM wellcheck.tblWellInfo;
```