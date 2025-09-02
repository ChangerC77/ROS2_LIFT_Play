# Data Collection
## 1. Download
```
cd ~/ARX
git clone https://github.com/ChangerC77/ROS2_LIFT_Play.git
```
## 2. camera
```
cd ~/ARX/ROS2_LIFT_Play/realsense/
```
```
colcon build
```
output
```
Starting >>> realsense2_camera_msgs
Finished <<< realsense2_camera_msgs [4.04s]                    
Starting >>> realsense2_camera
Starting >>> realsense2_description
Finished <<< realsense2_description [0.45s]                           
Finished <<< realsense2_camera [14.8s]                       

Summary: 3 packages finished [19.1s]
```
### 2.1 check the camera
```
cd ~/ARX/ROS2_LIFT_Play/realsense/
./search.sh
```
会同时打开一个新终端，并且开启3个摄像头窗口,，根据对应窗口的数字填入~/LIFT/ROS2_AC-one_Play/realsense/realsense.sh

<img src='imgs/1.png'>

output 
```
Found 3 device(s):
  - Serial: 218622279434 , USB: 3.2
  - Serial: 230422272806 , USB: 3.2
  - Serial: 218622274187 , USB: 3.2
```
如果出现USB: 2.1，则要检查3个camera的usb线是否接入到蓝色的端口中
```
Found 3 device(s):
  - Serial: 218622279434 , USB: 3.2
  - Serial: 230422272806 , USB: 3.2
  - Serial: 218622274187 , USB: 2.1
```

### 2.2 实时显示数据流
```
cd ~/ARX/ROS2_LIFT_Play/realsense/
./realsense.sh
```
检查realsense.sh的代码中camera参数是否填入准确
```
declare -A CAMS=(
  [camera_h]="218622274187"
  [camera_l]="218622279434"
  [camera_r]="230422272806"
)
```
```
ros2 run rqt_image_view rqt_image_view
```

依次检查
`left camera: /camera/camera_l/color/image_rect_raw`
`third_view: /camera/camera_h/color/image_rect_raw`
`right_view: /camera/camera_r/color/image_rect_raw`
```
ros2 run realsense2_camera list_camera_node 
```
```
Found 3 device(s):
  - Serial: 218622279434 , USB: 3.2
  - Serial: 230422272806 , USB: 3.2
  - Serial: 218622274187 , USB: 3.2
```
## 3. Data Collection
原本的代码启动会导致realsense掉线，所以需要按顺序启动LIFT的遥操作代码和ROS2_LIFT_PLAY的数据采集代码
### 3.1 teleoperation
```
cd ~/ARX/LIFT/00-sh/LIFT2-X5/ROS2
./LIFT2.sh
```
### 3.2 data collection
```
cd ~/ARX/ROS2_LIFT_Play/tools
./01_collect.sh
```
output
```
camera_r -> serial=_230422272806
camera_l -> serial=_218622279434
camera_h -> serial=_218622274187
```
new tab (camera 1)
```
[INFO] [launch]: All log files can be found below /home/arx/.ros/log/2025-09-02-23-30-49-365599-arx-3334758
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [launch.user]: 🚀 Launching as Normal ROS Node
[INFO] [realsense2_camera_node-1]: process started with pid [3335682]
[realsense2_camera_node-1] [INFO] [1756827050.518669836] [camera.camera_r]: RealSense ROS v4.56.0
[realsense2_camera_node-1] [INFO] [1756827050.518796249] [camera.camera_r]: Built with LibRealSense v2.56.5
[realsense2_camera_node-1] [INFO] [1756827050.518818430] [camera.camera_r]: Running with LibRealSense v2.56.5
[realsense2_camera_node-1] [INFO] [1756827050.527152138] [camera.camera_r]: Device with serial number 230422272806 was found.
[realsense2_camera_node-1] 
[realsense2_camera_node-1] [INFO] [1756827050.527202643] [camera.camera_r]: Device with physical ID /sys/devices/pci0000:00/0000:00:0d.0/usb2/2-3/2-3:1.0/video4linux/video0 was found.
[realsense2_camera_node-1] [INFO] [1756827050.527209966] [camera.camera_r]: Device with name Intel RealSense D405 was found.
[realsense2_camera_node-1] [INFO] [1756827050.527727818] [camera.camera_r]: Device with port number 2-3 was found.
[realsense2_camera_node-1] [INFO] [1756827050.527739164] [camera.camera_r]: Device USB type: 3.2
[realsense2_camera_node-1] [INFO] [1756827050.527831355] [camera.camera_r]: getParameters...
[realsense2_camera_node-1] [INFO] [1756827050.528506081] [camera.camera_r]: JSON file is not provided
[realsense2_camera_node-1] [INFO] [1756827050.528523233] [camera.camera_r]: Device Name: Intel RealSense D405
[realsense2_camera_node-1] [INFO] [1756827050.528528196] [camera.camera_r]: Device Serial No: 230422272806
[realsense2_camera_node-1] [INFO] [1756827050.528532503] [camera.camera_r]: Device physical port: /sys/devices/pci0000:00/0000:00:0d.0/usb2/2-3/2-3:1.0/video4linux/video0
[realsense2_camera_node-1] [INFO] [1756827050.528536752] [camera.camera_r]: Device FW version: 5.12.14.100
[realsense2_camera_node-1] [INFO] [1756827050.528540790] [camera.camera_r]: Device Product ID: 0x0B5B
[realsense2_camera_node-1] [INFO] [1756827050.528544360] [camera.camera_r]: Sync Mode: Off
[realsense2_camera_node-1] [WARN] [1756827050.618149257] [camera.camera_r]: re-enable the stream for the change to take effect.
[realsense2_camera_node-1] [WARN] [1756827050.619176134] [camera.camera_r]: re-enable the stream for the change to take effect.
[realsense2_camera_node-1] [INFO] [1756827050.620163292] [camera.camera_r]: Set ROS param depth_module.infra_profile to default: 848x480x30
[realsense2_camera_node-1] [INFO] [1756827050.625805887] [camera.camera_r]: Stopping Sensor: Depth Module
[realsense2_camera_node-1] [INFO] [1756827050.637193231] [camera.camera_r]: Starting Sensor: Depth Module
[realsense2_camera_node-1] [INFO] [1756827050.645976276] [camera.camera_r]: Open profile: stream_type: Color(0), Format: RGB8, Width: 640, Height: 480, FPS: 90
[realsense2_camera_node-1] [INFO] [1756827050.646012197] [camera.camera_r]: Open profile: stream_type: Depth(0), Format: Z16, Width: 640, Height: 480, FPS: 90
[realsense2_camera_node-1] [INFO] [1756827050.651235732] [camera.camera_r]: RealSense Node Is Up!
```
new tab (camera 2)
```
[INFO] [launch]: All log files can be found below /home/arx/.ros/log/2025-09-02-23-30-50-458125-arx-3340307
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [launch.user]: 🚀 Launching as Normal ROS Node
[INFO] [realsense2_camera_node-1]: process started with pid [3341191]
[realsense2_camera_node-1] [INFO] [1756827050.557783187] [camera.camera_l]: RealSense ROS v4.56.0
[realsense2_camera_node-1] [INFO] [1756827050.557863900] [camera.camera_l]: Built with LibRealSense v2.56.5
[realsense2_camera_node-1] [INFO] [1756827050.557871116] [camera.camera_l]: Running with LibRealSense v2.56.5
[realsense2_camera_node-1] [INFO] [1756827050.566916321] [camera.camera_l]: Device with serial number 230422272806 was found.
[realsense2_camera_node-1] 
[realsense2_camera_node-1] [INFO] [1756827050.566967374] [camera.camera_l]: Device with physical ID /sys/devices/pci0000:00/0000:00:0d.0/usb2/2-3/2-3:1.0/video4linux/video0 was found.
[realsense2_camera_node-1] [INFO] [1756827050.566974672] [camera.camera_l]: Device with name Intel RealSense D405 was found.
[realsense2_camera_node-1] [INFO] [1756827050.567523120] [camera.camera_l]: Device with port number 2-3 was found.
[realsense2_camera_node-1] [INFO] [1756827050.569158901] [camera.camera_l]: Device with serial number 218622279434 was found.
[realsense2_camera_node-1] 
[realsense2_camera_node-1] [INFO] [1756827050.569185022] [camera.camera_l]: Device with physical ID /sys/devices/pci0000:00/0000:00:0d.0/usb2/2-4/2-4:1.0/video4linux/video6 was found.
[realsense2_camera_node-1] [INFO] [1756827050.569190903] [camera.camera_l]: Device with name Intel RealSense D405 was found.
[realsense2_camera_node-1] [INFO] [1756827050.569666180] [camera.camera_l]: Device with port number 2-4 was found.
[realsense2_camera_node-1] [INFO] [1756827050.569678056] [camera.camera_l]: Device USB type: 3.2
[realsense2_camera_node-1] [INFO] [1756827050.569770929] [camera.camera_l]: getParameters...
[realsense2_camera_node-1] [INFO] [1756827050.570305563] [camera.camera_l]: JSON file is not provided
[realsense2_camera_node-1] [INFO] [1756827050.570321257] [camera.camera_l]: Device Name: Intel RealSense D405
[realsense2_camera_node-1] [INFO] [1756827050.570326252] [camera.camera_l]: Device Serial No: 218622279434
[realsense2_camera_node-1] [INFO] [1756827050.570330703] [camera.camera_l]: Device physical port: /sys/devices/pci0000:00/0000:00:0d.0/usb2/2-4/2-4:1.0/video4linux/video6
[realsense2_camera_node-1] [INFO] [1756827050.570335279] [camera.camera_l]: Device FW version: 5.12.14.100
[realsense2_camera_node-1] [INFO] [1756827050.570339849] [camera.camera_l]: Device Product ID: 0x0B5B
[realsense2_camera_node-1] [INFO] [1756827050.570343754] [camera.camera_l]: Sync Mode: Off
[realsense2_camera_node-1] [WARN] [1756827050.661226087] [camera.camera_l]: re-enable the stream for the change to take effect.
[realsense2_camera_node-1] [WARN] [1756827050.662157446] [camera.camera_l]: re-enable the stream for the change to take effect.
[realsense2_camera_node-1] [INFO] [1756827050.663033554] [camera.camera_l]: Set ROS param depth_module.infra_profile to default: 848x480x30
[realsense2_camera_node-1] [INFO] [1756827050.669683769] [camera.camera_l]: Stopping Sensor: Depth Module
[realsense2_camera_node-1] [INFO] [1756827050.682037659] [camera.camera_l]: Starting Sensor: Depth Module
[realsense2_camera_node-1] [INFO] [1756827050.691010680] [camera.camera_l]: Open profile: stream_type: Color(0), Format: RGB8, Width: 640, Height: 480, FPS: 90
[realsense2_camera_node-1] [INFO] [1756827050.691061820] [camera.camera_l]: Open profile: stream_type: Depth(0), Format: Z16, Width: 640, Height: 480, FPS: 90
[realsense2_camera_node-1] [INFO] [1756827050.696038228] [camera.camera_l]: RealSense Node Is Up!
```
new tab (camera 3)
```
[INFO] [launch]: All log files can be found below /home/arx/.ros/log/2025-09-02-23-30-51-589914-arx-3345883
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [launch.user]: 🚀 Launching as Normal ROS Node
[INFO] [realsense2_camera_node-1]: process started with pid [3346820]
[realsense2_camera_node-1] [INFO] [1756827052.039215753] [camera.camera_h]: RealSense ROS v4.56.0
[realsense2_camera_node-1] [INFO] [1756827052.039307699] [camera.camera_h]: Built with LibRealSense v2.56.5
[realsense2_camera_node-1] [INFO] [1756827052.039315457] [camera.camera_h]: Running with LibRealSense v2.56.5
[realsense2_camera_node-1] [INFO] [1756827052.050082797] [camera.camera_h]: Device with serial number 230422272806 was found.
[realsense2_camera_node-1] 
[realsense2_camera_node-1] [INFO] [1756827052.050151152] [camera.camera_h]: Device with physical ID /sys/devices/pci0000:00/0000:00:0d.0/usb2/2-3/2-3:1.0/video4linux/video0 was found.
[realsense2_camera_node-1] [INFO] [1756827052.050159139] [camera.camera_h]: Device with name Intel RealSense D405 was found.
[realsense2_camera_node-1] [INFO] [1756827052.050711671] [camera.camera_h]: Device with port number 2-3 was found.
[realsense2_camera_node-1] [INFO] [1756827052.052602149] [camera.camera_h]: Device with serial number 218622279434 was found.
[realsense2_camera_node-1] 
[realsense2_camera_node-1] [INFO] [1756827052.052647616] [camera.camera_h]: Device with physical ID /sys/devices/pci0000:00/0000:00:0d.0/usb2/2-4/2-4:1.0/video4linux/video6 was found.
[realsense2_camera_node-1] [INFO] [1756827052.052661854] [camera.camera_h]: Device with name Intel RealSense D405 was found.
[realsense2_camera_node-1] [INFO] [1756827052.053741645] [camera.camera_h]: Device with port number 2-4 was found.
[realsense2_camera_node-1] [INFO] [1756827052.055747250] [camera.camera_h]: Device with serial number 218622274187 was found.
[realsense2_camera_node-1] 
[realsense2_camera_node-1] [INFO] [1756827052.055791251] [camera.camera_h]: Device with physical ID /sys/devices/pci0000:00/0000:00:14.0/usb4/4-2/4-2:1.0/video4linux/video12 was found.
[realsense2_camera_node-1] [INFO] [1756827052.055805462] [camera.camera_h]: Device with name Intel RealSense D405 was found.
[realsense2_camera_node-1] [INFO] [1756827052.056746611] [camera.camera_h]: Device with port number 4-2 was found.
[realsense2_camera_node-1] [INFO] [1756827052.056779541] [camera.camera_h]: Device USB type: 3.2
[realsense2_camera_node-1] [INFO] [1756827052.056888444] [camera.camera_h]: getParameters...
[realsense2_camera_node-1] [INFO] [1756827052.058095175] [camera.camera_h]: JSON file is not provided
[realsense2_camera_node-1] [INFO] [1756827052.058127988] [camera.camera_h]: Device Name: Intel RealSense D405
[realsense2_camera_node-1] [INFO] [1756827052.058136309] [camera.camera_h]: Device Serial No: 218622274187
[realsense2_camera_node-1] [INFO] [1756827052.058143735] [camera.camera_h]: Device physical port: /sys/devices/pci0000:00/0000:00:14.0/usb4/4-2/4-2:1.0/video4linux/video12
[realsense2_camera_node-1] [INFO] [1756827052.058150701] [camera.camera_h]: Device FW version: 5.12.14.100
[realsense2_camera_node-1] [INFO] [1756827052.058157735] [camera.camera_h]: Device Product ID: 0x0B5B
[realsense2_camera_node-1] [INFO] [1756827052.058163789] [camera.camera_h]: Sync Mode: Off
[realsense2_camera_node-1] [WARN] [1756827052.166493016] [camera.camera_h]: re-enable the stream for the change to take effect.
[realsense2_camera_node-1] [WARN] [1756827052.168388110] [camera.camera_h]: re-enable the stream for the change to take effect.
[realsense2_camera_node-1] [INFO] [1756827052.173343967] [camera.camera_h]: Set ROS param depth_module.infra_profile to default: 848x480x30
[realsense2_camera_node-1] [INFO] [1756827052.188412158] [camera.camera_h]: Stopping Sensor: Depth Module
[realsense2_camera_node-1] [INFO] [1756827052.209441022] [camera.camera_h]: Starting Sensor: Depth Module
[realsense2_camera_node-1] [INFO] [1756827052.218666299] [camera.camera_h]: Open profile: stream_type: Color(0), Format: RGB8, Width: 640, Height: 480, FPS: 90
[realsense2_camera_node-1] [INFO] [1756827052.218737003] [camera.camera_h]: Open profile: stream_type: Depth(0), Format: Z16, Width: 640, Height: 480, FPS: 90
[realsense2_camera_node-1] [INFO] [1756827052.227317132] [camera.camera_h]: RealSense Node Is Up!
```
new tab
```
/usr/lib/python3/dist-packages/scipy/__init__.py:146: UserWarning: A NumPy version >=1.17.3 and <1.25.0 is required for this version of SciPy (detected version 1.26.0
  warnings.warn(f"A NumPy version >={np_minversion} and <{np_maxversion}"
Episode 0
Preparing to record episode 0
waiting 0 to start recording
Start recording program...
0
```