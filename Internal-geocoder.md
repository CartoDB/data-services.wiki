[geocoding.cartodb.com](http://geocoding.cartodb.com)

## API Response Format

### Parameters

| field  | explaination                                 | type   |
| ------ |:--------------------------------------------:| ------:|
| q      | input query text                             | text   |
| success| was it successfully geocoded?                | boolean|
| geom   | resolved geometry, NULL if none              | wkb    |
| c      | input country text if provided and variable  | text   |

* ```q``` will be searched on in lowercase but returned in input form
* ```c``` will always be returned in the form it was given, including empty string and NULL
* ```c``` will be resolved to an ISO code using a lookup dictionary
* ```c``` when NULL or empty will make the search for that entry fall back to countryless

## Existing Services

### Admin0 (Country) Polygons

##### Parameters

| name      | type    | optional? |
| --------- |:-------:| ---------:|
| name      | text[]  | false     |

##### Current coverage

Global

#### Example requests

```sql
SELECT (geocode_admin0_polygons(Array['Spain', 'USA', ''])).*
```

#### Links

[See it on the api](http://geocoding.cartodb.com/api/v2/sql?q=SELECT%20(geocode_admin0_polygons(Array[%27Spain%27,%20%27USA%27,%20%27%27])).*)

[See plpgsql](Geocoder-for-Admin0-Polygons)

### Admin1 (States/Provinces) Polygons

##### Parameters

| name      | type    | optional? |
| --------- |:-------:| ---------:|
| name      | text[]  | false     |
| country   | text[]  | true      |
| countries | text[]  | true      |

##### Current coverage

Global

#### Example requests

```sql
SELECT (geocode_admin1_polygons(Array['TX','Cuidad Real', 'sevilla'])).*
```

```sql
SELECT (geocode_admin1_polygons(Array['NH', 'Vermont'], 'United States')).*
```

```sql
SELECT (geocode_admin1_polygons(Array['az', 'az'], Array['Ecuador', 'USA'])).*
```

#### Links

[See it on the api](http://geocoding.cartodb.com/api/v2/sql?q=SELECT%20(geocode_admin1_polygons(Array[%27az%27,%20%27az%27],%20Array[%27Ecuador%27,%20%27USA%27])).*)

[See plpgsql](Geocoder-for-Admin1-Polygons)

### Named Places Points

##### Parameters

| name           | type    | optional? |
| -------------- |:-------:| ---------:|
| named_place    | text[]  | false     |
| country_code   | string  | true      |
| country_codes  | text[]  | true      |

##### Current coverage

Global

#### Example requests

```sql
SELECT (geocode_namedplace(Array['Madrid', 'New York City', 'sunapee'])).*
```

```sql
SELECT (geocode_namedplace(Array['sunapee', 'sunapeeee', 'New York City'], 'USA')).*
```

```sql
SELECT (geocode_namedplace(Array['sunapee', 'sunapeeee', 'New York City', 'Madrid'], Array['', 'US', 'United States', NULL])).*
```

```sql
SELECT (geocode_namedplace(
    Array['Portland', 'Portland', 'New York City'], 
    Array['Maine',    'Oregon',    NULL],
    'USA')).*
```

```sql
SELECT (geocode_namedplace(
    Array['Portland', 'Portland', 'New York City'], 
    Array['Maine','Oregon', null], 
    NULL)).*
```

#### Links

[See it on the api](http://geocoding.cartodb.com/api/v2/sql?q=SELECT%20(geocode_namedplace(Array[%27sunapee%27,%20%27sunapeeee%27,%20%27New%20York%20City%27,%20%27Madrid%27],%20Array[%27%27,%20%27US%27,%20%27United%20States%27,%20NULL])).*)

[See plpgsql](Geocoder-for-Named-Places)

### IP Addresses - Points

##### Parameters

| name           | type    | optional? |
| -------------- |:-------:| ---------:|
| IP query array  | text[]  | false     |

##### Current coverage

Global

#### Example request

```sql
SELECT (geocode_ip(Array['1.0.16.0', '::ffff:1.0.16.0', 'not an IP'])).*
```

#### Links

[See it on the api](http://geocoding.cartodb.com/api/v2/sql?q=SELECT%20(geocode_ip(Array[%271.0.16.0%27,%20%27::ffff:1.0.16.0%27,%20%27not%20an%20IP%27])).*)

[See plpgsql](Geocoder-for-IP-Addresses)

### Postal Code Polygons

##### Parameters

| name           | type    | optional? |
| -------------- |:-------:| ---------:|
| postal_code    | text[]  | false     |
| country_code   | string  | true      |
| country_codes  | text[]  | true      |

##### Current coverage

United States, Canada, Australia

#### Example requests

```sql
SELECT (geocode_postalcode_polygons(Array['10013','11201','03782'])).*
```

```sql
SELECT (geocode_postalcode_polygons(Array['10013','11201','03782'], 'USA')).*
```

```sql
SELECT (geocode_postalcode_polygons(Array['10013','G9H','03782'], Array['USA', 'Canada', 'US'])).*
```

#### Links

[See it on the api](http://bit.ly/1c3NEu8)

[See plpgsql](Geocoder-for-Postal-Code-Polygons)

### Postal Code Points

##### Parameters

| name           | type    | optional? |
| -------------- |:-------:| ---------:|
| postal_code    | text[]  | false     |
| country_code   | string  | true      |
| country_codes  | text[]  | true      |

##### Current coverage

Global [see list](http://bl.ocks.org/andrewxhill/raw/8922596/)

#### Example requests

```sql
SELECT (geocode_postalcode_points(Array['10013','11201','03782'])).*
```

```sql
SELECT (geocode_postalcode_points(Array['10013','11201','03782'], 'USA')).*
```

```sql
SELECT (geocode_postalcode_points(Array['10013','G9H','03782'], Array['USA', 'Canada', 'US'])).*
```

#### Links

[See it on the api](https://geocoding.cartodb.com/api/v2/sql?q=SELECT%20(geocode_postalcode_points(Array[%2710013%27,%27G9H%27,%2703782%27],%20Array[%27USA%27,%20%27Canada%27,%20%27US%27])).*)

[See plpgsql](Geocoder-for-Postal-Code-Points)
