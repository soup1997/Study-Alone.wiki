# CARLA
설정해야 하는것

1. Camera Intrinsic matrix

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

2. Transformation between IMU and Camera
3. Sensor's Rate (10 Hz, 100Hz each)
4. Ground Truth value (10 Hz)
5. IMU Bias value