# gf_sensor_relay
The <em>gf_sensor_relay</em> ROS node controls any assigned sensors on/off
relay, given the Geofrenzy entitlements dwell state.

## Issues
* The semantics of the Geofrenzy entitlement indices need to be resolved.
* A universal method, within ROS, needs to be address to controll the on/off
  state of various sensor types.

## Published Topics
* geofrenzy/image_raw ([sensor_msgs/Image][msgimage])

  This topic contains the raw, possibly censored, output image.

## Subscribed Topics
* geofrenzy/209/dwell/boolset (geofrenzy/GfDwellBoolset)

  This subscribed topic specifies the dwell state for a camera sensor.

  Note: The hard-coded 209 entitlement index needs a generalize semantic
  mappling.

* /laelaps/laelaps_camera/image_raw ([sensor_msgs/Image][msgimage])

  This subscribed topic contains the raw, uncensored input image.

  Note: The hard-coded '/laelaps/laelaps_camera' namespace needs to be set
  to a reasonable name, then use the ROS remap features to remap. 

## Services

## Parameters


<!-- links -->
[home]: https://github.com/roadnarrows-robotics/geofrenzy/wiki
[msgimage]: http://docs.ros.org/api/sensor_msgs/html/msg/Image.html
