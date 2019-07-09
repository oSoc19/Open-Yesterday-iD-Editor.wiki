To create Slippy Maps, we can use [Leaflet](https://leafletjs.com/). There's also OpenLayers but it's a lot heavier (it's a full npm package) and I couldn't make it work. On the other hand, Leaftlet is much lighter. Here's a minimal, self-contained example.

```html
<!DOCTYPE html>
<html>

<head>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.5.1/dist/leaflet.css" integrity="sha512-xwE/Az9zrjBIphAcBb3F6JVqxf46+CDLwfLMHloNu6KEQCAWi6HcDUbeOfBIptF7tcCzusKFjFw2yuvEpDL9wQ=="
    crossorigin="" />
  <script src="https://unpkg.com/leaflet@1.5.1/dist/leaflet.js" integrity="sha512-GffPMF3RvMeYyc1LWMHtK8EbPv0iNZ8/oTtHPx9/cc2ILxQ+u905qIwdpULaqDkyBKgOaB57QTMg7ztg8Jm2Og=="
    crossorigin=""></script>
</head>

<body>
  <div id="mapid" style="height:800px"></div>
</body>
<script>
  var map = L.map('mapid').setView([51.505, -0.09], 13);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
  }).addTo(map);
  var geoJsonStuff = /*your geojson stuff*/;
  L.geoJSON(geoJsonStuff).addTo(map);
</script>

</html>
```

Replace `/*your geojson stuff*/` by, well, your geojson stuff.

For instance, you can use this. It's for the trees in an area of Brussels.
```json
{
    "type": "FeatureCollection",
    "generator": "overpass-ide",
    "copyright": "The data included in this document is from www.openstreetmap.org. The data is made available under ODbL.",
    "timestamp": "2019-07-08T13:40:02Z",
    "features": [
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727465",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3468587,
            50.8502723
          ]
        },
        "id": "node/1333727465"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727467",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3470888,
            50.8503124
          ]
        },
        "id": "node/1333727467"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727469",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3474293,
            50.8505995
          ]
        },
        "id": "node/1333727469"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727471",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3469433,
            50.850323
          ]
        },
        "id": "node/1333727471"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727473",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3475511,
            50.8506417
          ]
        },
        "id": "node/1333727473"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727474",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3476972,
            50.8506815
          ]
        },
        "id": "node/1333727474"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727475",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3467716,
            50.8502226
          ]
        },
        "id": "node/1333727475"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727476",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.347133,
            50.850428
          ]
        },
        "id": "node/1333727476"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727477",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3478433,
            50.8507378
          ]
        },
        "id": "node/1333727477"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727478",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3469277,
            50.8502099
          ]
        },
        "id": "node/1333727478"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727480",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3475409,
            50.8504239
          ]
        },
        "id": "node/1333727480"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727482",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3470265,
            50.8503689
          ]
        },
        "id": "node/1333727482"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727483",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3476809,
            50.8504521
          ]
        },
        "id": "node/1333727483"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727485",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3470057,
            50.8502664
          ]
        },
        "id": "node/1333727485"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727487",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3478352,
            50.850488
          ]
        },
        "id": "node/1333727487"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727489",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3479833,
            50.8505251
          ]
        },
        "id": "node/1333727489"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727490",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3468407,
            50.8501582
          ]
        },
        "id": "node/1333727490"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/1333727491",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3471829,
            50.8503566
          ]
        },
        "id": "node/1333727491"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/4731090489",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3492903,
            50.8508451
          ]
        },
        "id": "node/4731090489"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/4731090490",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3492373,
            50.8510062
          ]
        },
        "id": "node/4731090490"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/4731090577",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3495159,
            50.8510254
          ]
        },
        "id": "node/4731090577"
      },
      {
        "type": "Feature",
        "properties": {
          "@id": "node/4731090578",
          "natural": "tree"
        },
        "geometry": {
          "type": "Point",
          "coordinates": [
            4.3494167,
            50.851011
          ]
        },
        "id": "node/4731090578"
      }
    ]
  }
```

We can also make it work with Overpass.
We need to send queries to Overpass, read the data and add points on the map.
The logic is quite simple, here's another self-contained, simple example.

```html
<!DOCTYPE html>
<html>

<head>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.5.1/dist/leaflet.css" integrity="sha512-xwE/Az9zrjBIphAcBb3F6JVqxf46+CDLwfLMHloNu6KEQCAWi6HcDUbeOfBIptF7tcCzusKFjFw2yuvEpDL9wQ=="
    crossorigin="" />
  <script src="https://unpkg.com/leaflet@1.5.1/dist/leaflet.js" integrity="sha512-GffPMF3RvMeYyc1LWMHtK8EbPv0iNZ8/oTtHPx9/cc2ILxQ+u905qIwdpULaqDkyBKgOaB57QTMg7ztg8Jm2Og=="
    crossorigin=""></script>
</head>

<body>
  <div id="mapid" style="height:800px"></div>
</body>
<script>
  var map = L.map('mapid').setView([50.837492103439295, 4.358825683593751], 13);

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
  }).addTo(map);
  var query = `
    /*
    This has been generated by the overpass-turbo wizard.
    The original search was:
    “tree”
    */
    [out:json][timeout:25];
    // gather results
    (
      // query part for: “tree”
      node["natural"="tree"](50.84971857928508,4.346758425235748,50.85121893446867,4.34958815574646);
    );
    // print results
    out body;
    >;
    out skel qt;
  `;

  function getGeoJSONObjectfromJSONString(rawJSON) {
    // First, parse the raw json.
    let json;
    try {
      json = JSON.parse(rawJSON);
    }
    catch(err) {
      console.error("oh, no! %o", err);
      console.log("Raw JSON that we tried to parse: %o", rawJSON);
      console.log("JSON Result: %o", json);
      return;
    }
    // Once that's done, gather the list of features. They're located in the "elements" part of the
    // JSON.
    if(json.elements != undefined) {
      let elements = json.elements;
      for (let i = 0; i < elements.length; i++) {
        let element = elements[i];
        L.marker(L.latLng(element.lat, element.lon)).addTo(map);
      }
    }
    else
      console.log("no luck!");
  }

  // Send the query asynchronously
  let xhttp = new XMLHttpRequest();
  query = "https://lz4.overpass-api.de/api/interpreter?data=".concat(query);
  query = encodeURI(query);
  xhttp.open("GET", query);
  xhttp.onreadystatechange = function() {
    // Only handle the result if the request has been completed
    if(this.readyState != 4) 
      return;
    // 200 is "ok", anything else is probably an error.
    if(this.status === 200)
      L.geoJSON(getGeoJSONObjectfromJSONString(this.responseText)).addTo(map);
    else
      console.error("Oh No! Status is " + this.status);
  }
  xhttp.send();
</script>

</html>
```