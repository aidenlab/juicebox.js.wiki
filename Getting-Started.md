### Dependencies
These are the CSS and Javascript files JuiceboxJS depends on:

```JavaScript
<!-- CSS -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css">
<link rel="stylesheet" href="https://code.jquery.com/ui/1.12.1/themes/redmond/jquery-ui.css"/>
<link rel="stylesheet" href="https://igv.org/web/beta/igv-beta.css">
<link rel="stylesheet" href="http://igv.org/web/jb/test/dist/juicebox.css">

<!-- Javascript -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/underscore.js/1.8.3/underscore-min.js"></script>
<script src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
<script src="https://code.jquery.com/ui/1.12.1/jquery-ui.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
<script src="https://igv.org/web/beta/igv-beta.min.js"></script>
<script src="http://igv.org/web/jb/test/dist/juicebox.js"></script>
```
### Usage
Create a `div` container with `id=app-container`:

```JavaScript
<div id="app-container">
<!-- Juicebox app will appear here -->
</div>
```

Add the following script

```JavaScript
<script type="text/javascript">
    $(document).ready(function () {

        var browser = hic.createBrowser($('#app-container'));
    });
</script>

```

To load a .hic map file 

```JavaScript
  
  browser.loadHicFile({
         url: url,    //  url string or File object
         name: name   //  display name for the map.  Optional, defaults to url
  }

```

To load a track

```JavaScript
  
  browser.loadTrack(config);

```
See https://github.com/igvteam/igv.js/wiki/Tracks for a description of the track config object.  The simplest possible track config contains a single property, the url.  For example

```JavaScript
  
  browser.loadTrack({url: "http://hgdownload.cse.ucsc.edu/goldenPath/hg19/encodeDCC/wgEncodeBroadHistone/wgEncodeBroadHistoneGm12878H3k4me3StdSig.bigWig"});

```

