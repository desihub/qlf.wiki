## Disclaimer

This is very preliminar and was not tested, but still it presents the idea. We expect to iterate with the online and offline pipeline groups and converge to a final proposal.

## Motivation

QLF must be compatible with the QA outputs produced by the Quick Look pipeline and the offline pipeline. We need a common data format that satisfies both pipelines and can be used by QLF.

## Considerations

- The offline pipeline processes a large number of exposures over several nights and favors an hierarchical format merging all the results possibly into a single file.

Example: [dc17a2_qa.json](http://portal.nersc.gov/project/desi/users/xavier/QA/dc17a2_qa.json)

-  The execution of the Quick Look pipeline over several cameras, exposures and nights is orchestrated by QLF but the QA results are ingested in the database right after the processing of each exposure. Thus, the hierarchical format is less interesting for the Quick Look pipeline which essentially produces QA results per camera (the smallest unit of work).

Example: [qa-snr-r0-00000000.yaml](http://portal.nersc.gov/project/desi/users/govinda/20160816/qa-snr-r0-00000000.yaml)

- One thing that is interesting for QLF is to merge the individual QA outputs of the Quick Look pipeline, initially split by QA metric, into a single file per camera. Doing so, in the present proposal the hierarchy of metrics and pipelines stages is preserved (see below).

- Also, we should be able to merge the individual Quick Look QA outputs split per camera into a single file containing results for several exposures and nights (Bob: is this required? do you see an use case for that?)

- One thing that is not clear to me from the offline pipeline is where data arrays are stored. In Quick Look we store data arrays (information for each target or fiber) in the QA outputs.  I guess we should uniformize this aspect too, right?

- Once we agree on the format we should work to uniformize the content. I imagine Quick Look metrics are a subset of the offline metrics. The metrics that are the same in both offline and online should have the same key in the QA DHS, right?

Despite the diferences between the offline and online cases, we can imagine a data format that can work for both and from which QLF can operate. 

## Proposal
The example below illustrates the proposed format of the QA HDS for one camera `r0`, from exposure `149`, and night `20190907`. In this case we have just _one element_ in the lists `nights`, `exposures` and `cameras`, but extending this to store results for several cameras, exposures and nights is straightforward. 

If we use this format for both the online and offline pipelines QLF can ingest the results seamlessly.

```javascript
{
  'nights': [
    {
      'night': '20190907',
      'exposures': [
        {
          'expid': '149',
          'flavor': 'science',
          'cameras': [
            {
              'camera': 'r0',
              'stages': [
                {
                  'stage': 'fluxcalib',
                  'metrics': [
                    {
                      'max_zp_off': [ 0.0, 72 ],
                      'nstars_fiber': 10
                    }
                  ],
                  'params': {
                    'max_zp_off': 0.2,
                    'zp_wave': 4800.0
                  }
                },
                {
                  'stage': 'skysub',
                  'metrics': [
                    {
                      'med_resid': -0.0670612932361081,
                      'nrej': 0
                    }
                  ],
                {
                  'params': {
                    'bin_sz': 0.1,
                    'per_resid': 95.0
                  }
                }

                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Using the QA HDS

Iterating over the data structure

For the offline case where we have several `nights`, `exposures` and `cameras` this can be more involved but below we present other ways to get data for especific `nights` or `exposures`.

```python
import json

with open('data.json') as f:    
    data = json.load(f)

for night in data['nights']:
    for exposure in night['exposures']:
        for camera in exposure['cameras']:
            for stage in camera['stages']:
                 for metric in stage['metrics']:
                     pass
```
I'm pretty sure pandas has a better way to access the data, for instance look at `pandas.Panel(dict)` and `to_frame()` methods.


For the online case, since we have just one night, one exposure and one camera its easy to access the data for a particular exposure or camera. 

```python
import json

with open('data.json') as f:    
    data = json.load(f)

exposure = data['nights'][0]['exposures'][0]

print(exposure['expid'])
print(exposure['flavor'])

camera = data['nights'][0]['exposures'][0]['cameras'][0]

for stage in camera['stages']:
    print(stage['metrics'])

```

Look up for a specific night in the QA HDS and return a list of exposures:

```python
import json

with open('data.json') as f:    
    data = json.load(f)

exposures = [night['exposures'] for night in data.items() if night['night']=='20190907']
```

Look up for a specific expid in the QA HDS and return a list of cameras:

```python
import json

with open('data.json') as f:    
    data = json.load(f)

night = None
expid = 149

for night in data.items():
    if expid in night['exposures]:
          night = night['night']
if night:
    cameras = night[night][expid].cameras
```

[Search for a specific value](https://stackoverflow.com/questions/22162321/search-for-a-value-in-a-nested-dictionary-python) in the QA DHS and return the path for it.

```python
def getpath(nested_dict, value, prepath=()):
    for k, v in nested_dict.items():
        path = prepath + (k,)
        if v == value: # found value
            return path
        elif hasattr(v, 'items'): # v is a dict
            p = getpath(v, value, path) # recursive call
            if p is not None:
                return p

with open('data.json') as f:    
    data = json.load(f)

print(getpath(data, '149'))

```






