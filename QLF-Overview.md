# Front-end
## Monitor

Real-time app that controls and presents current system data

### Features

- Start/Stop pipeline execution.
- Information about current exposure being processed.
- Follow evolution of pipeline steps for each camera.
   - Per camera log by clicking on the + on each camera process evolving line.  
- Log highlights pipeline’s checkpoints and run-time.
- QA information for each PA displayed as tooltip when mouse over a petal.
- Monitor new exposures as they are discovered.

## Processing History

Lists of all exposures processed by the pipeline.

### Features

- List 10 most recent processes (Updated real time)
- History containing all exposures processed. 
   - Can be filtered by exposure start and end date. (Not updated in real time)
   - Can be ordered by Process Id, Process Date, Exp Id, Tile ID, Obs date, Obs Time, RA, DEC, Exp Time
- QA column  :white_check_mark: (or :x:) for each exposure links to QA screen app.

## QA

Shows QA tests summary

### Features

- Process ID, Exposure ID, MJD and Date for the selected exposure
- Each camera petal divided by PA results are represented by colors
  - Grey - when there is a QA not found
  - Red -  alarm in a QA test 
  - Yellow - warning in a QA test
  - Green - *all* QA  tests in the step passed
- Drill down by clicking a petal (except when grey) 
  - Metrics are shown by either red or green, respectively failure or success
  - Graphs are shown with a short description 
  - All display for each step, spectrograph, and arm selection

## Observing History

Lists of all exposures available (and respective last QA results when processed)  

### Features

- List 10 most recent exposures (updated in real time).
- History containing all exposures.
 - They can be filtered by exposure start and end date. (not updated in real time).
 - It can be ordered by Exp Id, Tile ID, Obs date, Obs TIme, RA, DEC, Exp Time.
- QA column  :white_check_mark: (or :x:) for each exposure links to QA screen app (when process is available).
- Inside the history tab is possible to reprocess a selected exposure and add it to the end of the pipeline processing queue by selecting and clicking *Submit*.
- Filter flavour

## Configuration

### Features

- View QLF configuration
- View QL configuration

# Backend

## QLF Pipeline

Daemon running QL.

### Features

- Runs QL using a configuration
- Ingest QA files to database
- Display QA scalar metrics 

## Django API

Administrative back-end managing Front-end and Pipeline connections

### Features

- Provides an API
- Connects to QLF Daemon
- Manages Front-end websocket connections and REST services
- Connects to databases (currently using only a local postgres database)

## Bokeh Server

### Features

- Generate QA graphs for drill downs
