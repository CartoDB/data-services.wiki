Geocoder Synonym Tables
=======================
Documentation for the creation of the geocoder synonym tables.

## Admin1_synonyms

### Data Source
(see the wiki page: [Geocoder Data Sources #admin1-statesprovinces](https://github.com/CartoDB/data-services/wiki/Geocoder-Datasources#admin1-statesprovinces))

- natural earth data: ne_10m_admin_1_states_provinces (version 3.0) which is currently stored in Geocoding.CartoDB as ne_admin1_v3

### Process

```
-- insert data from ne_admin_1 into admin1_synonyms
INSERT INTO admin1_synonyms (name, rank, adm0_a3, adm1_code)
    SELECT name, 0,  adm0_a3, adm1_code
    FROM ne_admin1_v3;

-- separate data from the name_alt column from ne_admin1_v3 using `|` as a delimiter and insert into admin1_synonyms as new rows with a rank=1
INSERT INTO admin1_synonyms (name, rank, adm0_a3, adm1_code) 
SELECT 
    regexp_split_to_table(ne_admin1_v3.name_alt, E'\\|' ) AS name,
    1, adm0_a3, adm1_code
FROM
    ne_admin1_v3;

-- add the abbrev as a rank = 2
INSERT INTO admin1_synonyms(name, rank, adm0_a3, adm1_code )
SELECT abbrev, 2, adm0_a3, adm1_code
FROM ne_admin1_v3;

-- add the postal code as rank = 3
INSERT INTO admin1_synonyms(name, rank, adm0_a3, adm1_code)
SELECT postal, 3, adm0_a3, adm1_code
FROM ne_admin1_v3;

-- add gn_name as rank = 4
INSERT INTO admin1_synonyms(name, rank, adm0_a3, adm1_code)
SELECT gn_name, 4, adm0_a3, adm1_code
FROM ne_admin1_v3 ;

-- remove all cases where name is NULL
DELETE FROM admin1_synonyms WHERE name IS NULL;

-- remove all cases where a name is duplicated with a higher rank
DELETE FROM admin1_synonyms 
    WHERE cartodb_id IN (
        SELECT 
            cartodb_id 
        FROM 
            admin1_synonyms a 
        WHERE 
            0 < (
                SELECT count(*) 
                FROM admin1_synonyms 
                WHERE name_ = a.name_ 
                  AND adm1_code = a.adm1_code 
                  AND rank < a.rank));
```

**name_** column is automatically filled by a [trigger on **name**](https://github.com/CartoDB/data-services/wiki/Indexes-and-triggers#triggers). You never need to fill any value into **name_** manually.

### Ranks

| rank number | origin data                        | origin column | description    |
|-------------|------------------------------------|---------------|----------------|
| 0           | natural earth 10m states provinces | name          | literal name   |
| 1           | natural earth 10m states provinces | name_alt      | alternate name |
| 2           | natural earth 10m states provinces | abbrev        | abbreviation   |
| 3           | natural earth 10m states provinces | postal        | postal code    |
| 4           | natural earth 10m states provinces | gn_name       | ?              |

__notes:__

- The `adm1_code` column is being used as a primary key.

### To Do

- check other columns to see if they’re worth importing into table
  - ~~`abbrev` seems like a worthy candidate~~
- the column `iso3` doesn't exist in the updated / version 3 of ne_10m_admin1 data. Believe it was changed to `adm0_a3` but we should double check this. _Note:_ This is not a province synonym. We are using it to match with admin0 polygons.


## Template_For_Additional_Table_Name

### Data Source

- x y z

### Process

```
-- SQL code here
```

### To Do

- a b c