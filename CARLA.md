# CARLA
설정해야 하는것

1. Camera Intrinsic matrix
2. Transformation between IMU and Camera
3. Sensor's Rate (10 Hz, 100Hz each)
4. Ground Truth value (10 Hz)
5. IMU Bias value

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