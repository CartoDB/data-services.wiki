## Admin0 (Countries)
### Polygons
__Note:__ Table name is being changed to ne_admin1_v3 


| Coverage        | Geometry Type | Source             | Original Source URL                                                                                               | Date Created | Date Modified | Modified By | Meta Data Wiki |
|-----------------|---------------|--------------------|-------------------------------------------------------------------------------------------------------------------|--------------|---------------|-------------|----------------|
| global          | polygon       | Natural Earth Data | http://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/cultural/ne_10m_admin_0_countries.zip |              |               |             |                |


#### Table Creation

- table created by importing ne_10m_admin_0_countries.shp


## Admin1 (States/Provinces)

### Polygons

##### [global_province_polygons](https://geocoding.cartodb.com/tables/global_province_polygons/)
__Note:__ Table name is being changed to ne_admin1_v3 

| Coverage           | Geometry Type | Source | Original Source URL | Date Created | Date Modified | Modified By | Meta Data Wiki |
|--------------------|---------------|--------|---------------------|--------------|---------------|-------------|----------------|
|Global                    |Polygon               |Quattro Shapes admin1       |http://static.quattroshapes.com/qs_adm1.zip                     |              |               |             |                |
| Global | Polygon | Quattro Shapes admin1 regions | http://static.quattroshapes.com/qs_adm1_region.zip | | | | |
|Global | Polygon | Natural Earth Data admin1 states provinces | http://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/cultural/ne_10m_admin_1_states_provinces.zip | | | | |

#### Table Creation

- table created by importing ne_10m_admin_1_states_provinces.shp


## Postal codes

### Polygons

##### [global_postal_code_polygons](https://geocoding.cartodb.com/tables/global_postal_code_polygons/)


| Coverage                    | Geometry Type | Source           | Original Source URL                                                                         | Date Created | Date Modified | Modified By | Meta Data Wiki |
|-----------------------------|---------------|------------------|---------------------------------------------------------------------------------------------|--------------|---------------|-------------|----------------|
| USA                         | polygon       | US Census Bureau | http://www2.census.gov/geo/tiger/TIGER2013/ZCTA5/tl_2013_us_zcta510.zip                     |              |               |             |                |
| Australia                   | polygon       | AUS Census       | http://www.abs.gov.au/AUSSTATS/abs@.nsf/DetailsPage/2033.0.55.0012011?OpenDocument          |              |               |             |                |
| Canada                   | polygon       | CAN Forward      | http://www12.statcan.gc.ca/census-recensement/2011/geo/bound-limit/bound-limit-2011-eng.cfm |              |               |             |                |

#### Table Creation

- insert from US Census ZCTA data

	```
	INSERT INTO global_postal_code_polygons (the_geom, geoid10, mtfcc10, postal_code_num, zcta5ce10,  postal_code, the_geom_webmercator iso3) 
	SELECT the_geom, ZCTA5CE10, MTFCC10, ZCTA5CE10, ZCTA5CE10, ZCTA5CE10, the_geom_webmercator, 'USA'  
	FROM tl_2013_us_zcta510
	```
- insert from AUS

  ```
  -- to do: sql code here
  ```
  
- insert from CAN

  ```
  -- to do: sql code here
  ```


### Points

##### [global_postal_code_points](https://geocoding.cartodb.com/tables/global_postal_code_points/)

| Coverage           | Geometry Type | Source | Original Source URL | Date Created | Date Modified | Modified By | Meta Data Wiki |
|--------------------|---------------|--------|---------------------|--------------|---------------|-------------|----------------|
|Global                    |Point               |GeoNames        |http://download.geonames.org/export/zip/                     |              |               |             |                |

#### Table Creation

- to do: description of importing data and sql

## Named places

##### [global_cities_points](https://geocoding.cartodb.com/tables/global_cities_points/)

| Coverage           | Geometry Type | Source | Original Source URL | Date Created | Date Modified | Modified By | Meta Data Wiki |
|--------------------|---------------|--------|---------------------|--------------|---------------|-------------|----------------|
|Global                    |Point               |GeoNames        |http://download.geonames.org/export/dump/                     |              |               |             |                |
|                    |               |        |                     |              |               |             |                |

#### Table Creation

- to do: description of importing data and sql

## IP Addresses

##### [ip_address_locations](https://geocoding.cartodb.com/tables/ip_address_locations)

| Coverage           | Geometry Type | Source | Original Source URL | Date Created | Date Modified | Modified By | Meta Data Wiki |
|--------------------|---------------|--------|---------------------|--------------|---------------|-------------|----------------|
|Global                    |point               |http://dev.maxmind.com/geoip/geoip2/geolite2/        |                     |              |               |             |                |
|                    |               |        |                     |              |               |             |                |


#### Table Creation

- to do: description of importing data and sql
