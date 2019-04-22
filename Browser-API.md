## Browser API ##

After initialization, the browser can be controlled using the functions described below. 

* loadTrack(config)
* search(locusOrGene)
* zoomIn()
* zoomOut()
* visibilityChange()

#### loadTrack ####

Returns a promise to load and configure a track.
See the [Tracks page](https://github.com/igvteam/igv.js/wiki/Tracks-2.0) for more detail on configuration options.

```
browser.loadTrack({
  url: 'http://data.broadinstitute.org/igvdata/1KG/b37/data/HG02450/alignment/HG02450.mapped.ILLUMINA.bwa.ACB.low_coverage.20120522.bam',
  label: 'HG02450'
    })
.then(function (newTrack) {
  alert("Track loaded: " + newTrack.name;
})
.catch(function (error)  {
   // Handle error
})
 ```

#### search ####
       
Search by annotation symbol
```
   browser.search('EGFR');
```
By default the search function uses a webservice to query positions of RefSeq genes for genome "hg19".  This can be overriden during initialization by supplying a url to a custom webservice.  For details see [Browser initialization](https://github.com/igvteam/igv.js/wiki/Browser).

Additionally, one or more annotation tracks can be used to back the "search" function by setting the searchable property to true.  See [Tracks](https://github.com/igvteam/igv.js/wiki/Tracks) for more details.

The search function can also be passed an explicit location,  for example
```
   browser.search('chr10:1000-2000')
```


#### zoom ####

Zoom in by a factor of 2 
```
    browser.zoomIn();
``
Zoom out by a factor of 2 
```
    browser.zoomOut();
```

#### visibilityChange ####

Signal a change in visibility, typically from hidden  (e.g. display:none) to shown  (e.g. display:block).  This is necessary because changes in display attribute do not trigger events.
```
    igv.visibilityChange();
```
   
To target a specific igv browser instance

```
    browser.visibilithChange();
    
   
To support integration with the host app the following browser method is provided: 

* setCustomCursorGuideMouseHandler({ bp, start, end, interpolant })

#### setCustomCursorGuideMouseHandler ####

Pass genomic location and mouse location with respect to trackContainer to host app.
The data is transmitted as the cursor guide is manipulated across the track container.

```
Parameters:
bp - cursor-guide location. base-pair units.
start - track start location. base-pair units.
end - track end location. base-pair units.
interpolant - cursor-guide location. 0 - 1 units.

    browser.setCustomCursorGuideMouseHandler(({ bp, start, end, interpolant }) => {
        
    });
