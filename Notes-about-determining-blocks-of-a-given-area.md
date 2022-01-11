# Introduction
Given a need to draw a rectangle of a given area based on a long lat
## Supporting Material
  * https://pypi.org/project/haversine/
  * http://www.movable-type.co.uk/scripts/latlong.html

## Technique
1. Assume a given starting point. 
2. Find the square root of the given area. 
3. Use the 'llFromDistance' function shown below to determine the long/lats of the containing box

```
let llFromDistance = function(latitude, longitude, distance, bearing) {
	// taken from: https://stackoverflow.com/a/46410871/13549	
    // distance in KM, bearing in degrees

    const R = 6378.1;                         // Radius of the Earth
    const brng = bearing  	* Math.PI / 180;     // Convert bearing to radian
    let lat = latitude	* Math.PI / 180;      // Current coords to radians
    let lon = longitude	* Math.PI / 180;

    // Do the math magic
    lat = Math.asin(Math.sin(lat) * Math.cos(distance / R) + Math.cos(lat) * Math.sin(distance / R) * Math.cos(brng));
    lon += Math.atan2(Math.sin(brng) * Math.sin(distance / R) * Math.cos(lat), Math.cos(distance/R)-Math.sin(lat)*Math.sin(lat));

    // Coords back to degrees and return
    return [ (lat  * 180 / Math.PI), (lon  * 180 / Math.PI) ];

}

let pointsOnMapCircle = function(latitude, longitude, distance, numPoints) {
	const points = [];
  for (let i=0; i <= numPoints - 1; i++) {
  	const bearing = Math.round((360 / numPoints) * i);
    console.log(bearing, i);
  	const newPoints = llFromDistance(latitude, longitude, distance, bearing);
    points.push(newPoints);
  }
 return points;
}

// Generate 8 points on a 200 meter radius from a center of a Colloseum in Rome.
const points = pointsOnMapCircle(41.890242042122836, 12.492358982563019, 0.2, 8);


let geoJSON =  {
  "type": "FeatureCollection",
  "features": []
};
points.forEach((p) => {
	geoJSON.features.push({
      "type": "Feature",
      "properties": {},
      "geometry": {
        "type": "Point",
        "coordinates": [
          p[1],
          p[0]
        ]
      }
    });
});

console.log(llFromDistance(48.8567, 2.3508, 32, 270))
   
document.getElementById('res').innerHTML = JSON.stringify(geoJSON, true, 2);
```    

