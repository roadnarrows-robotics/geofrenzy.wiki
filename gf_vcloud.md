# gf_vcloud
The <em>gf_vcloud</em> ROS node provides depth sensor functions
for Geofrenzy virtual fences.

## Published Topics
* geofrenzy/cloud ([sensor_msgs/PointCloud2][msgpcl])

  Point cloud delineating the Geofrenzy virtual fences.

## Subscribed Topics
* geofrenzy/featureCollection/distance (geofrenzy/GfDistFeatureCollection)

  The distance feature collection specifies as set of geographical features.
  Each feature specifies as set of fences along with their associated 
  entitlement. The fences are distances from a requestor's fix location.

## Services

## Parameters
* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_cloud_op_mode
  (integer, default: 0)

  Specifies the operation mode for <em>gf_vcloud</em>.

  - 0 (sensor): Operate with the a posteriori knowledge detected from a virtual
    depth+color scanning sensor.
  - 1 (grid): Operate with full a priori knowledge of fences to generate a grid
    of points.

  Units: enum

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_cloud_width
  (integer, default: 160)

  Point cloud sensor horizontal resolution.
  The horizontal scanning field of view is divided into width discrete
  scan steps.
 
  Modes: 0(sensor)<br>
  Units: number of steps

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_cloud_height
  (integer, default: 120)

  Point cloud sensor vertical resolution.
  The vertical scanning field of view is divided into height discrete
  scan steps.
 
  Modes: 0(sensor)<br>
  Units: number of steps

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_cloud_hfov_min
  (double, default: -&pi;/2 (-90&deg;))

  Specifies the virtual sensor's minimum horizontal field of view angle
  measured counter-clockwise from the x+ axis.

  Modes: 0(sensor)<br>
  Units: radians

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_cloud_hfov_max
  (double, default: &pi;/2 (90&deg;))

  Specifies the virtual sensor's maximum horizontal field of view angle
  measured counter-clockwise from the x+ axis.

  Modes: 0(sensor)<br>
  Units: radians

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_cloud_vfov_min
  (double, default: &pi;/4 (45&deg;))

  Specifies the virtual sensor's minimum vertical field of view angle
  measured downward from the z+ axis.

  Modes: 0(sensor)<br>
  Units: radians

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_cloud_vfov_max
  (double, default: &pi;/2 (90&deg;))

  Specifies the virtual sensor's maximum vertical field of view angle
  measured downward from the z+ axis.

  Modes: 0(sensor)<br>
  Units: radians

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_cloud_nearest_only
  (boolean, default: false)

  Normally, in sensor operation mode, the virtaul sensor has superman's x-ray
  vision to see through all fence surfaces. If set to true, surfaces in the
  forground obscure background surfaces from being detected.

  Modes: 0(sensor)<br>

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_cloud_grid_size
  (double, default: 1.0)

  Horizontal and vertical grid size.

  Modes: 1(grid)<br>
  Units: meters

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_cloud_out_fmt
  (integer, default: 1)

  Published PointCloud2 output format.

  - 0(xyz): FLOAT32 x-y-z format.
  - 1(xyzrgb): FLOAT32 x-y-z, UINT8 r-g-b format.
  - 2(xyzrgba): FLOAT32 x-y-z, UINT8 r-g-b-a format.

  Modes: 0(sensor), 1(grid)<br>
  Units: enum

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_global_frame
  (string, default: "map")

  Global frame of reference for transformations.

  Modes: 0(sensor), 1(grid)

* ~gf_vcloud_<b><em>gci</em></b>/geofrenzy_robot_frame
  (string, default: "base_footprint")

  Robot frame of reference for transformations.

  Modes: 0(sensor), 1(grid)

<!-- links -->
[home]: https://github.com/roadnarrows-robotics/geofrenzy/wiki
[msgpcl]: http://docs.ros.org/api/sensor_msgs/html/msg/PointCloud2.html
[msgfcgeo]: https://github.com/roadnarrows-robotics/geofrenzy/wiki/msg/GfGeoFeatureCollection.html
