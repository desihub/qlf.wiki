

![ICS QLF interface](qlf/docs/ics_qlf.png)

ICS will provide a python module called `ICSInterface` to query the `exposureDB`.

We have two methods, one to return summary information for the latest exposure or for a range of exposures:

```python
ICSInterface.get_exposure_summary(data_range=None, expid_range=None, require_data_written=True)
```

this method returns a dictionary with the following keys (corresponding to the database column names, not necessarily identical to the FITS header keys):
```
- expid
- skyra (telra)
- skydec (teldec) 
- exptime 
- program (dark, grey, bright)
- tile_id (tile) 
- exptype (or flavor?) 
- date (dateobs) (UTC)
- night (*)
- seeing
- airmass
- transparency
- skylevel
- s2n
- data_written (flag defining that the data is ready to be used)
- data_location (ICS file system path, it is not decided yet if it will be readable by other subsystems)
```
* TODO: discuss definition of night

and another method to get the files associated to an exposure, the destination can be provided by us (if ICS does the copy) or we the `data_location` field to execute `rsync` on our side.

``` python
ICSInterface.get_exposure_files(expid, dest=None, overwrite=True)
```

List of files returned:

- Exposure (a single file with 30 HDUs)
- Calibration files (Fiber flat, Arc exposures, etc)

