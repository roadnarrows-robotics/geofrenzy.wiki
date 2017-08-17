# gf_map_server
The <em>gf_map_server</em> ROS node provides the ROS [map_server][mapserver]
functions for Geofrenzy virtual fences.

## Published Topics
* geofrenzy/map ([nav_msgs/OccupancyGrid][msgmap])

  This topic specifies a 2D grid map, in which each cell represents the
  probability of occupancy. The map is populated with the fence locations.

* geofrenzy/map_metadata ([nav_msgs/MapMetaData][msgmapmeta])

  This topic hold basic information about the characterists of the
  OccupancyGrid.

## Subscribed Topics
* geofrenzy/featureCollection/distance (geofrenzy/GfDistFeatureCollection)

  The distance feature collection specifies as set of geographical features.
  Each feature specifies as set of fences along with their associated 
  entitlement. The fences are distances from a requestor's fix location.

## Services
* geofrenzy/get_map ([nav_msgs/GetMap][srvgetmap])

  Get the current occupancy grid.

## Parameters
* ~gf_map_server_<b><em>gci</em></b>/geofrenzy_map_width
  (integer, default: 250)

  The map width for the occupancy grid.

  Units: pixels 

* ~gf_map_server_<b><em>gci</em></b>/geofrenzy_map_height
  (integer, default: 250)

  The map height for the occupancy grid.

  Units: pixels 

* ~gf_map_server_<b><em>gci</em></b>/geofrenzy_map_resolution
  (double, default: 0.2)

  The map resolution for the occupancy grid.

  Units: meters per pixel

* ~gf_map_server_<b><em>gci</em></b>/geofrenzy_global_frame
  (string, default: "map")

  Global frame of reference for transformations.

* ~gf_map_server_<b><em>gci</em></b>/geofrenzy_robot_frame
  (string, default: "base_footprint")

  Robot frame of reference for transformations.

<!-- links -->
[home]: https://github.com/roadnarrows-robotics/geofrenzy/wiki
[mapserver]: http://wiki.ros.org/map_server
[msgmap]: http://docs.ros.org/api/nav_msgs/html/msg/OccupancyGrid.html
[msgmapmeta]: http://docs.ros.org/api/nav_msgs/html/msg/MapMetaData.html
[srvgetmap]: http://docs.ros.org/api/nav_msgs/html/srv/GetMap.html
[msgfcgeo]: https://github.com/roadnarrows-robotics/geofrenzy/wiki/msg/GfGeoFeatureCollection.html
