# Package Summary
This is a ROS package by GeoNetwork which provides open-source nodes, tools,
and examples to interface with GeoNetwork's platform for managing smart
geofences. This software package is intended for implementation on robots,
drones, smart vehicles and other location-aware devices. The package is
designed to work seamlessly in the ROS ecosystem including ROS's sensor-move
navigation framework.

* Maintainer status: maintained
* Maintainers: Chris Stradman <chris.stradtman@geo.network>
* Authors:
  - Robin D Knight <robin.knight@roadnarrows.com>
  - Bill Coon <bill@roadnarrows.com>
  - Chris Stradman <chris.stradtman@geo.network>
* License: Apache 2.0
* Source: git [https://github.com/roadnarrows-robotics/geofrenzy.git][gfsrc]
(branch: main)

# Nodes
The geofrenzy package provides a set of nodes to seemlessly integrate
the [Geofrenzy Portal][gfportal] network into the standard ROS robotics
ecosystem.

## geofrenzy

[![Geofrenzy Overview][gfoverview]][gfoverview]

In the above overview diagram, **_gci_** is an assigned Geofrenzy Class Index.
Multiple instantances, each with different class index, may run concurrently.

The geofrenzy nodes:
* [gf_server][gfserver] Geofrenzy portal bridge server. 
* [gf_map_server][gfmapserver] Geofrenzy map server. 
* [gf_vcloud][gfvcloud] Geofrenzy virtual fence point cloud 'sensor'.
* [gf_sensor_relay][gfsensorrelay] Geofrenzy entitlements sensor relay control.

<!-- links and images -->
[gfsrc]: https://github.com/roadnarrows-robotics/geofrenzy.git
[gfportal]: https://portal.geofrenzy.net
[gfwiki]: https://github.com/roadnarrows-robotics/geofrenzy/wiki
[gfserver]: https://github.com/roadnarrows-robotics/geofrenzy/wiki/gf_server
[gfmapserver]: https://github.com/roadnarrows-robotics/geofrenzy/wiki/gf_map_server
[gfvcloud]: https://github.com/roadnarrows-robotics/geofrenzy/wiki/gf_vcloud
[gfsensorrelay]: https://github.com/roadnarrows-robotics/geofrenzy/wiki/gf_sensor_relay
[gfoverview]: https://github.com/roadnarrows-robotics/geofrenzy/wiki/images/gfoverview.png
