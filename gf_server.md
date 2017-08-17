# gf_server
The <em>gf_server</em> ROS node provides the bridge service between the native
Geofrenzy Portal
protocol located in the "cloud" and the ROS robotic ecosystem. The Portal
provides situational awareness of access rights within registered areas
(fences).
This information retrieved is in the form of a json feature collection string
specifying fence perimeters and entitlements.

## Backgroud
The complexities of ground and airspace access rights (entitlements) and
dynamic airspace regions and flight corridors have grown.
In respect to robotics and intelligent systems, the primary forcing agents
effecting complexity are:
* Unmanned Aircraft System (UAS)
* Autonomous ground vehicles
* Mobile Digital Rights Management (mDRM)
* Rapid flexibility

### Use Cases
#### Don't Look
A virtual fence can be defined for a restricted airspace for drones where:
1) The drone cannot fly lower than 100 feet.
2) No active cameras are allowed within the airspace.

#### Fire
With an emergency situation, such as a fire, a temporary restricted airspace
can be quickly registered and disseminated to limit access only to emergency
personnel and vehicles.

#### Shhh
A theater complex can define a set of fences, each circumscribing a theater.
Within each fence, all mobiles are forced to enter silent mode.
Sweet.

## Terms and Concepts
#### What is a feature collection?
A feature collection is simply a collection of features.

#### What is a feature?
A feature specifies a set of entitlements associated with a set of fences.

#### What is a fence?
A fence is a virtual area with a perimeter specified as a list of latitude
and longitude coordinates defining a polygonal area.
A fence is typically closed, but is not required to be so.

#### What is an entitlement?
An entitlement defines rights and privileges of the associated fences, along
with an 'in' or 'out' dwell state. There a several defined data types associated
with an entitlement.

#### What is a Geofrenzy Class Index?
A Geofrenzy Class Index is a 64-bit integer **_gci_** that
uniquely identifies each registered user.
It is used by the Geofrenzy Portal to identify the requestor
along with identifying feature ownership.

#### What is a Geofrenzy Entitlement Index?
A Geofrenzy Entitlement Index is a 64-bit integer **_gei_** that provides
semantic information about an entitlement.

## Issues
* Given the current Geofrenzy Portal implemenation, each ROS gf_server node
must run under a unique class index name. A better approach may be as a
stateless server, independent of the user.
* The data returned from the Geofrenzy Portal will most likely change to 
various types of requests.
* The semantic context of entitlements must be more rigorously defined.

## Execution Cycle
1. Recieve current latitue, longitude, and altitude fix from requestor.
2. If the new fix is greater than minimum distance from the last fix:
   1. Fetch data from Portal or from a file.
   2. Update internal information.
   3. Publish 

## Published Topics
* geofrenzy/featureCollection/json (geofrenzy/GfJsonFeatureCollection)

  The Json feature collection specifies as set of geographical features
  encoded as a json string.

* geofrenzy/featureCollection/geo (geofrenzy/GfGeoFeatureCollection)

  The geographical feature collection specifies as set of geographical features.
  Each feature specifies as set of fences along with their associated 
  entitlements. The fences are specified in geographic latitude and longitude
  coordinates.

* geofrenzy/featureCollection/distance (geofrenzy/GfDistFeatureCollection)

  The distance feature collection specifies as set of geographical features.
  Each feature specifies as set of fences along with their associated 
  entitlement. The fences are distances from a requestor's fix location.

* geofrenzy/**_gei_**/dwell/json (geofrenzy/GfDwellJson)

  A Json dwell message specifies a current entitlement in relation to the
  tracked location, encoded as a Json string.
  Per each entitlement found in the retrieved feature collection,
a json dwell message will be published.

* geofrenzy/**_gei_**/dwell/boolset (geofrenzy/GfDwellBoolset)

  A boolset entitlement message specifies a set of boolean bits relevant to the
  class and entitlement indices. 
  Per each boolset entitlement found in the retrieved feature collection,
  a boolset dwell message will be published.

* geofrenzy/**_gei_**/dwell/color (geofrenzy/GfDwellColor)

  A color entitlement message specifies color attributes relevant to the
  class and entitlement indices. 
  Per each color entitlement found in the retrieved feature collection,
  a color dwell message will be published.

* geofrenzy/**_gei_**/dwell/profile (geofrenzy/GfDwellProfile)

  A profile entitlement message specifies a generalized unsigned integer
  value attributes relevant to the class and entitlement indices. 
  Per each profile entitlement found in the retrieved feature collection,
  a profile dwell message will be published.

* geofrenzy/**_gei_**/dwell/threshold (geofrenzy/GfDwellThreshold)

  A threshold entitlement message specifies an upper and lower threshold
  relevant to the class and entitlement indices. 
  Per each threshold entitlement found in the retrieved feature collection,
  a threshold dwell message will be published.

## Subscribed Topics
* /fix ([sensor_msgs/NavSatFix][msgfix])

  Requestor's navigation satellite fix.

## Services
* geofrenzy/get_entitlement (geofrenzy/GetEntitlement)

  Get an entitlement from the retrieved feature collection. The returned
  entitlement is encoded as a json string.

* geofrenzy/get_entitlement (geofrenzy/GetEntitlementList)

  Get the list of Geofrenzy entitlement indices and base data types for all
  entitlements in the retrieved feature collection.

## Parameters
* ~gf_server_<b><em>gci</em></b>/geofrenzy_min_distance (double, default: 0.0)

  The minimum distance threshold. Any distances from the last fixed location
  less than the minimum are treated as the same location.

  Units: meters 

* ~gf_server_<b><em>gci</em></b>/geofrenzy_roi_level (double, default: 6000.0)

  The Geofrenzy Portal region of interest level. Geofrenzy features greater
  than this distance will not be retrieved.

  Units: meters

* ~gf_server_<b><em>gci</em></b>/geofrenzy_fence_filename (string, default: None)

  As an alternative to accessing the Geofrenzy Portal, a local file maybe 
  specified. The contents of the file must be specified as a json feature
  collection. The file is reread every loop cycle so that it may be
  updated externally. File locking is used for contention control.

<!-- links -->
[home]: https://github.com/roadnarrows-robotics/geofrenzy/wiki
[msgfix]: http://docs.ros.org/api/sensor_msgs/html/msg/NavSatFix.html
[msgfcgeo]: https://github.com/roadnarrows-robotics/geofrenzy/wiki/msg/GfGeoFeatureCollection.html
