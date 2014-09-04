New 'common data' tables will be 'stored' in 'http://common-data.cartodb.com'. Follow the instructions below to start adding new data:

1. Upload your data to common-data account.
2. It will be created as PRIVATE, once the ["snapshot task"](#questions) is completed, table will be PUBLIC.
3. Add the necessary metadata. If **label** is not set, table won't be categorized and it won't be visible.
  - Title: Title of the data, it will be showed as it is typed, if it is empty, name will be showed.
  - Description
  - License
  - Source

4. If you develop CartoDB in your local environment, you will be able to check if it appears correctly. PRIVATE tables will be visible in the your local common data section.
5. If you think that everything is ok, leave it as it is and wait for the ["snapshot task"](#questions) to be completed (Usually at 6:00am GMT+1).
6. Check next day if it appears in the common-data section for everybody.


## Questions?

### How does the snapshot task work?
Avoiding future problems with our SQL API, @rochoa has created a task to generate a copy of all tables stored in 'common-data' account. It works:

- It will be run at 6.00am GMT+1 every day, checking if a table has been changed/added/removed.
- It will generate a table copy (exported as SHP, table_name.zip) *only if it has a tag applied*.
- Once it is finished, If the table is PRIVATE, it will turn into PUBLIC.

 