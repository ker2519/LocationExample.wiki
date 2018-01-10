##  Calculating distance between two geographic locations
> http://developer.android.com/reference/android/location/Location.html
> Look into distanceTo or distanceBetween. You can create a Location object from a latitude and longitude:
``` java
Location locationA = new Location("point A");

locationA.setLatitude(latA);
locationA.setLongitude(lngA);

Location locationB = new Location("point B");

locationB.setLatitude(latB);
locationB.setLongitude(lngB);

float distance = locationA.distanceTo(locationB);
```

Reference : [https://stackoverflow.com/questions/8049612/calculating-distance-between-two-geographic-locations](https://stackoverflow.com/questions/8049612/calculating-distance-between-two-geographic-locations)