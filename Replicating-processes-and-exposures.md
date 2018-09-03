You can replicate a base process or generate exposures based on the last exposure on the database changing only RA and DEC following this steps

1. Enter the container `docker exec -it backend_qlf_1 bash`
2. Change `framework/bin/generate_mock_data.py` to generate esposures or processes based on a previous one

Generate exposures:
```python
MockData().generate_exposure()
```
Generate 100 processes based on process_id 3 (you have to have at least one process on the database):
```python
for i in range(100):
    MockData().generate_process(3)
```
3. Run `python framework/bin/generate_mock_data.py`