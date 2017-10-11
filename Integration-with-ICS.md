- ICS will provide an API to query the opsDB

`ICSLib.get_last_expid()` returns expid of the last observed exposure, observation date, program and flavor

- Then we get the URI to transfer files to QLF local disk  (using possibly `rsync`)

`ICSLib.get_files(expid)` returns:

- Exposure (a single file with 30 HDUs)
- Calibration files (Fiber flat, Arc exposures, etc)
- Exposure metadata, fibermap, ETC data and telemetry data will be obtained from opsDB 

For reference, here is the code used in Quick Reduce/SISPI integration:

```python
import SISPIlib.exposure as exposure
from qr import ingest_exposure_short

# We discover the last expid

last_id = exposure.get_latest_expid()

while exposure.Exposure(last_id).file_uri is None:
    last_id = last_id - 1

data = exposure.Exposure(last_id).get_summary()

data['filename']= exposure.Exposure(last_id).file_uri

# Then depending on the obstype we register the expousure metadata in the QR DB (including the file name which is used to retrieve the exposure later)

if data['obstype'] in ['object', 'zero', 'dome flat', 'sky flat']:
                try:
                    ingest_exposure_short(str(last_expnum), image_name, obstype, filter, date, object)
                except Exception, error:
                    logging.error("Error ingesting %s: %s"%(image_name, error))
```

