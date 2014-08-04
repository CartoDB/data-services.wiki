Geocoder Synonym Tables
=======================
Documentation for the creation of the geocoder synonym tables.

## Admin0_synonyms
For use with the admin0_geocoder.

#### Data Source
(see the wiki page: [Geocoder Data Sources #admin0-countries](https://github.com/CartoDB/data-services/wiki/Geocoder-Datasources#admin0-countries))

- natural earth data: ne_10m_admin_0_countries (version 3.0) which is currently stored in Geocoding.CartoDB as ne_admin0_v3

### Process
```
---- Subdivide France into subregions ----
-- Split French Guiane from France
INSERT INTO ne_admin0_v3 (the_geom, adm0_a3, admin)

WITH a AS (SELECT (ST_Dump(the_geom)).geom geom,adm0_a3  FROM ne_admin0_v3 WHERE ST_Intersects(the_geom, CDB_LatLNg(4, -53)))

SELECT geom, 'GUF', 'French Guiane'  FROM a WHERE ST_Intersects(geom, ST_Buffer(CDB_LatLNg(4, -53), 8));

-- Split Corse from France
INSERT INTO ne_admin0_v3 (the_geom, adm0_a3, admin)

WITH a AS (SELECT (ST_Dump(the_geom)).geom geom,adm0_a3  FROM ne_admin0_v3 WHERE ST_Intersects(the_geom, CDB_LatLNg(42.14, 9.12)))

SELECT ST_Collect(geom), 'FRH', 'Corse'  FROM a WHERE ST_Intersects(geom, ST_Buffer(CDB_LatLNg(42.14, 9.12), 2));

-- Split Reunion from France
INSERT INTO ne_admin0_v3 (the_geom, adm0_a3, admin)

WITH a AS (SELECT (ST_Dump(the_geom)).geom geom,adm0_a3  FROM ne_admin0_v3 WHERE ST_Intersects(the_geom, CDB_LatLNg(-21.12, 55.51)))

SELECT ST_Collect(geom), 'REU', 'Reunion'  FROM a WHERE ST_Intersects(geom, ST_Buffer(CDB_LatLNg(-21.12, 55.51),2));

-- Remove the above three from the FRA polygon
WITH a AS (SELECT (ST_Dump(the_geom)).geom geom  FROM ne_admin0_v3 WHERE adm0_a3 = 'FRA')
UPDATE ne_admin0_v3 SET the_geom = (SELECT ST_Union(geom) FROM a WHERE NOT ST_intersects(geom, (SELECT ST_Union(the_geom) FROM ne_admin0_v3 WHERE adm0_a3 IN ('GUF', 'FRH', 'REU')))) WHERE adm0_a3 = 'FRA' 

---- ADMIN0_SYNONYMS ---
-- insert data from ne_admin_0 into admin0_synonyms
-- the name column from ne_10m_countries is assigned a rank of 0
INSERT INTO admin0_synonyms (name, rank, adm0_a3)
    SELECT name, 0, adm0_a3 
    FROM ne_admin0_v3

-- separate data from the name_alt column from ne_admin0_v3 using `|` as a delimiter 
-- and insert into admin1_synonyms as new rows with a rank=1
INSERT INTO admin0_synonyms (name, rank, adm0_a3) 
SELECT 
    regexp_split_to_table(ne_admin0_v3.name_alt, E'\\|' ) AS name, 1, adm0_a3
FROM
    ne_admin0_v3

-- insert ad0_a3  codes as synonyms with a rank = 3
INSERT INTO admin0_synonyms (name, rank, adm0_a3) 
SELECT 
    adm0_a3, 3,  adm0_a3
FROM
    ne_admin0_v3  

-- insert abbrv as name with a rank = 4
INSERT INTO admin0_synonyms (name, rank,  adm0_a3) 
SELECT 
    abbrev, 4, adm0_a3
FROM
    ne_admin0_v3

-- insert formal_en as name with a rank = 5
INSERT INTO admin0_synonyms (name, rank,  adm0_a3) 
SELECT 
    formal_en, 5, adm0_a3
FROM
    ne_admin0_v3

-- insert brk_name as name with a rank = 6
INSERT INTO admin0_synonyms (name, rank,  adm0_a3) 
SELECT 
    brk_name, 6, adm0_a3
FROM
    ne_admin0_v3

-- insert formal_fr as name with a rank = 7
INSERT INTO admin0_synonyms (name, rank,  adm0_a3) 
SELECT 
    formal_fr, 7, adm0_a3
FROM
    ne_admin0_v3
    
-- insert iso_a2 as name with a rank = 8    
INSERT INTO admin0_synonyms (name, rank, adm0_a3)
SELECT
    iso_a2, 8, adm0_a3
FROM
    ne_admin0_v3

-- remove all cases where name is NULL
DELETE FROM admin0_synonyms WHERE name IS NULL

-- remove all cases where a name is duplicated with a higher rank
DELETE FROM admin0_synonyms 
    WHERE cartodb_id IN (
        SELECT 
            cartodb_id 
        FROM 
            admin0_synonyms a 
        WHERE 
            0 < (
                SELECT count(*) 
                FROM admin0_synonyms 
                WHERE name_ = a.name_ 
                  AND adm0_a3 = a.adm0_a3 
                  AND rank < a.rank))
```

**name_** column is automatically filled by a [trigger on **name**](https://github.com/CartoDB/data-services/wiki/Indexes-and-triggers#triggers). You never need to fill any value into **name_** manually.

### Ranks

| rank number | origin data                 | origin column | description          |
|-------------|-----------------------------|---------------|----------------------|
| 0           | natural earth 10m countries | name          | literal name     |
| 1           | natural earth 10m countries | name_alt      | alternate name       |
| 2           |                             |               |                      |
| 3           | natural earth 10m countries | adm0_a3       | 3 digit country code |
| 4           | natural earth 10m countries | abbrev        | abbreviation         |
| 5           | natural earth 10m countries | formal_en     | formal english       |
| 6           | natural earth 10m countries | brk_name      | ?                    |
| 7           | natural earth 10m countries | formal_fr     | formal french        |

__notes:__ 

- The column `adm0_a3` will be used as a unique identifier.
- The ranks are somewhat arbitrarily organized and should be modified later based on our users use of the geocoder (will users more commonly geocode an adm0_a3 or abbreviation?) 
- I also forgot to assign a `rank` of `2` to a synonym.

## Admin1_synonyms

### Data Source
(see the wiki page: [Geocoder Data Sources #admin1-statesprovinces](https://github.com/CartoDB/data-services/wiki/Geocoder-Datasources#admin1-statesprovinces))

- natural earth data: ne_10m_admin_1_states_provinces (version 3.0) which is currently stored in Geocoding.CartoDB as ne_admin1_v3

### Process

```
-- insert data from ne_admin_1 into admin1_synonyms
INSERT INTO admin1_synonyms (name, rank, adm0_a3, adm1_code)
    SELECT name, 0,  adm0_a3, adm1_code
    FROM ne_admin1_v3

-- separate data from the name_alt column from ne_admin1_v3 using `|` as a delimiter and insert into admin1_synonyms as new rows with a rank=1
INSERT INTO admin1_synonyms (name, rank, adm0_a3, adm1_code) 
SELECT 
    regexp_split_to_table(ne_admin1_v3.name_alt, E'\\|' ) AS name,
    1, adm0_a3, adm1_code
FROM
    ne_admin1_v3

-- add the abbrev as a rank = 2
INSERT INTO admin1_synonyms(name, rank, adm0_a3, adm1_code )
SELECT abbrev, 2, adm0_a3, adm1_code
FROM ne_admin1_v3

-- add the postal code as rank = 3
INSERT INTO admin1_synonyms(name, rank, adm0_a3, adm1_code)
SELECT postal, 3, adm0_a3, adm1_code
FROM ne_admin1_v3

-- add gn_name as rank = 4
INSERT INTO admin1_synonyms(name, rank, adm0_a3, adm1_code)
SELECT gn_name, 4, adm0_a3, adm1_code
FROM ne_admin1_v3 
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

- delete rows that share same name but differ in rank.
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