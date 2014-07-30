Geocoder Synonym Tables
=======================
Documentation for creation of synonym tables.

## Admin0_synonyms
For use with the admin0_geocoder.

__data sourced from__

- natural earth data: ne_10m_admin_0_countries (version 3.0) which is currently stored in Geocoding.CartoDB as ne_admin0_v3

__Process:__

```
-- insert data from ne_admin_0 into admin0_synonyms
INSERT INTO admin0_synonyms (name, rank, woe_id, country_iso3)
    SELECT name, 0, woe_id, adm0_a3 
    FROM ne_admin0_v3

-- separate data from the name_alt column from ne_admin0_v3 using `|` as a delimiter and insert into admin0_synonyms as new rows with a rank=1
INSERT INTO admin0_synonyms (name, rank, woe_id, country_iso3) 
SELECT 
    regexp_split_to_table(ne_admin0_v3.name_alt, E'\\|' ) AS name,
    1, woe_id, adm0_a3
FROM
    ne_admin0_v3

-- set all the data in the name field to lower case
UPDATE admin0_synonyms SET name = lower(name)
```

__To-Do:__

- delete rows that share name but differ in rank
- check other columns to see if they’re worth importing into table
- the column iso3 doesn't exist in the updated / version 3 of ne_10m_admin1 data. Believe it was changed to adm0_a3 but we should double 

## Admin1_synonyms

__data sourced from__

- natural earth data: ne_10m_admin_1_states_provinces (version 3.0) which is currently stored in Geocoding.CartoDB as ne_admin1_v3

__Process:__

```
-- insert data from ne_admin_1 into admin1_synonyms
INSERT INTO admin1_synonyms (name, rank, woe_id, country_iso3)
    SELECT name, 0, woe_id, adm0_a3 
    FROM ne_admin1_v3

-- separate data from the name_alt column from ne_admin1_v3 using `|` as a delimiter and insert into admin1_synonyms as new rows with a rank=1
INSERT INTO admin1_synonyms (name, rank, woe_id, country_iso3) 
SELECT 
    regexp_split_to_table(ne_admin1_v3.name_alt, E'\\|' ) AS name,
    1, woe_id, adm0_a3
FROM
    ne_admin1_v3
    
-- add the country code column iso_3166_2 with a rank=999
INSERT INTO admin1_synonyms(name, rank, woe_id, country_iso3)
SELECT iso_3166_2, 999, woe_id, adm0_a3
FROM ne_admin1_v3

-- set all the data in the name field to lower case
UPDATE admin1_synonyms SET name = lower(name)
```


__To-Do:__

- delete rows that share same name but differ in rank.
- check other columns to see if they’re worth importing into table
  - `abbrev` seems like a worthy candidate
- the column `iso3` doesn't exist in the updated / version 3 of ne_10m_admin1 data. Believe it was changed to `adm0_a3` but we should double check this. _Note:_ This is not a province synonym. We are using it for the `country_iso3` column data so that each province synonym has a corresponding 3 letter country code.

## Template_For_Additional_Table_Name

__data sourced from__

- x y z

__Process:__

```
-- SQL code here
```

__To-Do:__

- a b c