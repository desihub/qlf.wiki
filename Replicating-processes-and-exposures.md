You can replicate a base process or generate exposures based on the last exposure on the database changing only RA and DEC following this steps

1. Enter the container `docker exec -it qlf_app_1 bash`
2. Execute the generate_mock_data.py script in backend/framework/bin selecting the base night, number of days and number of exposures per day.

Example generating 3 days with 5 exposures starting at night 20190101

```shell 
python generate_mock_data.py 20190101 --days 3 --exps 5
```