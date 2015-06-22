# Data services test suite

The suite of tests available under geocoder/test/test.sh needs to be run directly in the database that includes the data and functions to be tested.

The scope of this test library is to:

* Guarantee a minimum on the quality of the generated data (i.e.: the countries database contains the appropriate number of countries).
* Check that the result of the described functions matches with the expected behaviour (i.e.: Geocoding "Rome" in Italy will return a point with the appropriate coordinates).

