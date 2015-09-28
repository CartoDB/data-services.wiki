**Deprecated, please, check https://github.com/CartoDB/data-services/tree/master/geocoder instead**

## Text array

#### Usage

```sql
SELECT (geocode_admin0_polygons(Array['Spain', 'USA', ''])).*;
```

#### Function

```sql
CREATE OR REPLACE FUNCTION geocode_admin0_polygons(name text[])
  RETURNS SETOF geocode_admin_v1 AS $$
  DECLARE 
    ret geocode_admin_v1%rowtype;
  BEGIN
  FOR ret IN
    SELECT
       q, geom, CASE WHEN geom IS NULL THEN FALSE ELSE TRUE END AS success
    FROM (
      SELECT 
        q, (
          SELECT the_geom 
          FROM global_admin0_polygons
          WHERE iso3 = (SELECT iso3 FROM country_decoder
          WHERE trim(lower(d.q)) = ANY (synonyms) LIMIT 1)
        ) geom
      FROM (SELECT unnest(name) q) d
    ) v
  LOOP 
    RETURN NEXT ret;
  END LOOP;
  RETURN;
END
$$ LANGUAGE 'plpgsql' SECURITY DEFINER;
```