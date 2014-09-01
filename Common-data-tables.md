New 'common data' tables will be 'stored' in 'http://common-data.cartodb.com'. Follow the instructions below to know how to add new data:

1. Upload your data to common-data account.
2. It will be created as PRIVATE, only PUBLIC tables will be showed in production, so don't worry.
3. Add the necessary metadata. If **label** is not set, table won't be categorized and it won't be visible.
  - Title: Title of the data, it will be showed as it is typed, if it is empty, name will be showed.
  - Description
  - License
  - Source

4. If you develop CartoDB in your local environment, you will be able to check if it appears correctly. PRIVATE tables will be visible in the your local common data section.
5. If you think that everything is ok, set your new data table to PUBLIC.
6. It will appear in the common-data section for everybody, check it in any case.


## Questions?

### Do we use SQL API to import these data?
No, we create a snapshot of each file and we store them in S3, preventing problems with our SQL API.
So, each time a table is updated/added/removed, snapshot script is launched and it will generate/add/remove changed files. 
