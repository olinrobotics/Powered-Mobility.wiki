# Libraries

- [Intel Realsense](https://github.com/intel-ros/realsense)
- (LIDAR) [URG Node](http://wiki.ros.org/urg_node)

# Setup Wheelchair ...

In `/etc/network/interfaces`:

```
allow-hotplug can0
iface can0 can static
        bitrate 125000
        up /sbin/ip link set $IFACE down
        up /sbin/ip link set $IFACE up type can restart-ms 10
```