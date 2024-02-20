# CARLA
설정해야 하는것

## 1. Camera Intrinsic matrix

![Screenshot from 2024-02-13 19-39-46](https://github.com/soup1997/Study-Alone/assets/86957779/83444bd5-040c-485e-9f84-1cd69e2d1e13)


```python
# Build the K projection matrix:
# K = [[Fx,  0, image_w/2],
#      [ 0, Fy, image_h/2],
#      [ 0,  0,         1]]
self.image_w = self.camera_bp.get_attribute("image_size_x").as_int()
self.image_h = self.camera_bp.get_attribute("image_size_y").as_int()
self.fov = self.camera_bp.get_attribute("fov").as_float()
self.focal = self.image_w / (2.0 * np.tan(self.fov * np.pi / 360.0))

# In this case Fx and Fy are the same since the pixel aspect ratio is 1
self.K = np.identity(3)
self.K[0, 0] = self.K[1, 1] = self.focal
self.K[0, 2] = self.image_w / 2.0
self.K[1, 2] = self.image_h / 2.0
```

in kitti dataset

P2: 7.070912000000e+02 0.000000000000e+00 6.018873000000e+02 4.688783000000e+01 0.000000000000e+00 7.070912000000e+02 1.831104000000e+02 1.178601000000e-01 0.000000000000e+00 0.000000000000e+00 1.000000000000e+00 6.203223000000e-03

fx,fy : 7.070912000000e+02\
cx: 6.018873000000e+02\
cy: 1.831104000000e+02

image_width: 1203.7746\
image_height: 366.2208\
fov: 80 degree

```xml
{   
    "objects": 
    [
        {
            "type": "vehicle.tesla.model3",
            "id": "ego_vehicle",
            "sensors": 
            [
                {
                    "type": "sensor.camera.rgb",
                    "id": "rgb_front",
                    "spawn_point": {"x": 1.1439709, "y": -0.2464092, "z": 1.7260961, "roll": 0.0, "pitch": 0.0, "yaw": 0.0},
                    "image_size_x": 1200,
                    "image_size_y": 370,
                    "fov": 80.0,
                    "sensor_tick":0.1
                },
                {
                    "type": "sensor.camera.rgb",
                    "id": "rgb_view",
                    "spawn_point": {"x": -4.5, "y": 0.0, "z": 2.8, "roll": 0.0, "pitch": 20.0, "yaw": 0.0},
                    "image_size_x": 640,
                    "image_size_y": 480,
                    "fov": 90.0,
                    "attached_objects":
                    [
                        {
                            "type": "actor.pseudo.control",
                            "id": "control"
                        }
                    ]
                },
                {
                    "type": "sensor.other.gnss",
                    "id": "gnss",
                    "spawn_point": {"x": 0.0, "y": 0.0, "z": 0.0},
                    "noise_alt_stddev": 0.0, "noise_lat_stddev": 0.0, "noise_lon_stddev": 0.0,
                    "noise_alt_bias": 0.0, "noise_lat_bias": 0.0, "noise_lon_bias": 0.0,
                    "sensor_tick":0.05
                },
                {
                    "type": "sensor.other.imu",
                    "id": "imu",
                    "spawn_point": {"x": 0.0, "y": 0.0, "z": 0.0, "roll": 0.0, "pitch": 0.0, "yaw": 0.0},
                    "noise_accel_stddev_x": 0.0, "noise_accel_stddev_y": 0.0, "noise_accel_stddev_z": 0.0,
                    "noise_gyro_stddev_x": 0.0, "noise_gyro_stddev_y": 0.0, "noise_gyro_stddev_z": 0.0,
                    "noise_gyro_bias_x": 0.0, "noise_gyro_bias_y": 0.0, "noise_gyro_bias_z": 0.0,
                    "sensor_tick":0.05
                },
                {
                    "type": "sensor.other.collision",
                    "id": "collision",
                    "spawn_point": {"x": 0.0, "y": 0.0, "z": 0.0}
                },
                {
                    "type": "sensor.other.lane_invasion",
                    "id": "lane_invasion",
                    "spawn_point": {"x": 0.0, "y": 0.0, "z": 0.0}
                },
                {
                    "type": "sensor.pseudo.tf",
                    "id": "tf"
                },
                {
                    "type": "sensor.pseudo.objects",
                    "id": "objects"
                },
                {
                    "type": "sensor.pseudo.odom",
                    "id": "odometry"
                },
                {
                    "type": "sensor.pseudo.speedometer",
                    "id": "speedometer"
                },
                {
                    "type": "actor.pseudo.control",
                    "id": "control"
                }
            ]
        }
    ]
}

```