# gf_server

what is a feature collection?

what is a feature?

what is a fence?

what is an entitlement?

what is a geofrenzy class index?

what is a geofrenzy entitlement index?

## Issues

## Published Topics
* geofrenzy/featureCollection/json ()

* geofrenzy/featureCollection/geo (geofrenzy/GfGeoFeatureCollection)

* geofrenzy/featureCollection/dist

## Subscribed Topics
* /fix ([sensor_msgs/NavSatFix][msgfix])

## Services
* geofrenzy/get_entitlement ()

## Parameters
* ~gf_server_<b><em>idx</em></b>/geofrenzy_min_distance (double, default: 0.0)

  The minimum distance threshold. Any distances from the last fixed location
  less than the minimum is treated as the same location.

  Units: meters 

* ~gf_server_<b><em>idx</em></b>/geofrenzy_roi_level (double, default: 6000.0)

  The Geofrenzy Portal region of interest level. Geofrenzy features greater
  than this distance will not be retrieved.

  Units: meters

* ~gf_server_<b><em>idx</em></b>/geofrenzy_fence_filename (string, default: None)

  As an alternative to accessing the Geofrenzy Portal, a local file maybe 
  specified. The contents of the file must be specified as a json feature
  collection.

  The file is reread every loop cycle so that the file may be updated
  externally. File locking is used for contention control.

<!-- links -->
[msgfix]: http://docs.ros.org/api/sensor_msgs/html/msg/NavSatFix.html
[msgfcgeo]: https://github.com/roadnarrows-robotics/geofrenzy/wiki/msg/GfGeoFeatureCollection.html
