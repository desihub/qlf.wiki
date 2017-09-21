- ICS will provide an API to query the opsDB

`ICSLib.get_last_expid()` returns expid of the last observed exposure, observation date, program and flavor

- Then we get the URI to transfer files to QLF local disk  (using possibly `rsync`)

`ICSLib.get_files(expid)` returns:

- Exposure (a single file with 30 HDUs)
- Calibration files (Fiber flat, Arc exposures, etc)
- Exposure metadata, fibermap, ETC data and telemetry data will be obtained from opsDB 
