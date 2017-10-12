Adding new cities to the package currently requires the following steps:

1. Modify all necessary `src/` files and write the appropriate routine in [`bikedata-files.R`](https://github.com/ropensci/bikedata/blob/master/R/bikedata-files.R).
2. Add city to [`R/utils.R/convert_city_names`](https://github.com/ropensci/bikedata/blob/master/R/utils.R#L8-L46).
3. Add entry to [`R/database-stats.R/bike_demographic_data`](https://github.com/ropensci/bikedata/blob/master/R/database-stats.R#L498-L512).
4. Update [`R/storebikedata.R/get_bike_cities`](https://github.com/ropensci/bikedata/blob/master/R/store-bikedata.R#L279-L310) and [`../get_flist_city`](https://github.com/ropensci/bikedata/blob/master/R/store-bikedata.R#L322-L356).
5. Add entry to [`R/bikedata-files.R/get_bike_files`](https://github.com/ropensci/bikedata/blob/master/R/bikedata-files.R#L120-L138).
6. Potentially change [`R/data-time-functions.R/convert_dates_to_filenames`](https://github.com/ropensci/bikedata/blob/master/R/date-time-functions.R#L219-L251).
7. Potentially add city-specific function to [`R/stations.R`](https://github.com/ropensci/bikedata/blob/master/R/stations.R)
8. Put new data in test data (can be done later)

Test data are created with this script:
```
bike_write_test_data (tempdir ())
bikedb <- file.path (getwd (), "testdb.sqlite")│
store_bikedata (data_dir = tempdir (), bikedb = bikedb)
index_bikedata_db (bikedb = bikedb)
```
Then the `bikedb` is moved manually to `/inst/data`.