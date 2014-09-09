New 'common data' tables will be 'stored' in 'http://common-data.cartodb.com'.

There are a couple of tables in common-data account: [meta_dataset](https://common-data.cartodb.com/tables/meta_dataset) and [meta_category](https://common-data.cartodb.com/tables/meta_category) that store the public tables and categories information about the common-data public datasets.

## How to add a new common-data dataset
1. Upload your data to common-data account. It will be created as *PRIVATE*.
2. Publishing new common-data tables requires to add new rows to `meta_dataset` with the `name`, `description`, `source`, `license`, `meta_category_id ` and the `tabname`. `tabname` is the table name you uploaded in step 1.
  * `meta_category_id` must exist in meta_category table, if you want to add/remove/edit a category you can do it in that table.
5. Make the table PUBLIC so it's accesible for everybody.
6. If you create a new category, don't forget the category image. As you can check in the meta_category table, exists an image_url column. You have to upload it in our S3 servers, if you need the credentials, ask for them :).
An example of category image:
https://s3.amazonaws.com/common-data.cartodb.net/administrative.png.
7. You can [check the common data changes in the very same common-data account](https://common-data.cartodb.com/dashboard/common_data).

## Questions?
### Is there any check about categories or table names in meta_dataset table?
There is a constraint in meta_category_id so it's not possible to add an invalid category. 
```sql
CONSTRAINT meta_dataset_meta_category_id_fkey FOREIGN KEY (meta_category_id)
      REFERENCES public.meta_category (cartodb_id)
```
There is NO check about the table name right now. WIP.
