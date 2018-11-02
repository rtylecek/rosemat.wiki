# ROSEMAT
 Ground Truth Annotation Tool

![UI](https://raw.githubusercontent.com/rtylecek/rosemat/master/rosemat-ui.png)

## Requirements

* Matlab R2016b or later
* Matlab [Robotic System Toolbox](https://uk.mathworks.com/products/robotics.html)
* Matlab [Image Processing Toolbox](https://uk.mathworks.com/help/images/index.html)
* [EpicFlow](https://github.com/suhangpro/epicflow) for next frame transfer (included, wrapper)
   - must initialize submodule or clone into `utils/epicflow`

## Run

Start `AnotForm.m` from Matlab desktop.

## Initialization

1. Load calibration (camera icon) -> kalibr camchain-xyz.yaml
2. Load semantic 3D model (cube icon) -> point cloud .ply
3. Load ROS bagfile (open BAG icon) -> .bag
4. Save workspace (diskette) -> select folder ('around hedge') 
  * Will save workspace.yaml
  * Next time you can load workspace (folder icon) -> select the same folder and 1.2.3. will be done for you.

## Draw controls

* Left button = draw label of selected semantic class around mouse position (brush size = region) 
* Right button = remove label at mouse position (brush size = region) 
* Middle button = pan (move around image)
* Mouse wheel = zoom to cursor (press '1' to reset)
  * + ctrl = change brush size

## Commands

### Fill semantic area
Flood fill selected label in an area of Unknown (0) label up to borders given by other labels in annotation.

### Fill image area

Flood fill selected label from clicked position area based on same intensity of image.
Tolerance is controlled by Brush size.

### Project 3D model

Project labels from 3D points to the current frame

### Transfer labels

Transfer label from current frame to the next one

## Keyboard shortcuts

| key  | action |
| ---- | ----- |
|  z    |   go to previous frame    |
|  x    |   go to next frame    |
|  shift + z    |   skip 10 frames forward    |
|  shift + x    |   skip 10 frames back    |
|   c   |   copy to next    |
|   p   |   pick label under cursor    |
|   f   |   fill semantic area    |
|   g   |   fill image area    |
|   l   |   draw straight line (enter to end) + thickness with slider  |
|   u   |   undo    |
|   i   |   redo    |
|   1   |   reset zoom    |
|   t   |   transfer to next    |
|   `   |   change camera mode |
|   0   |   reset camera to default pose |
|   \   |   opacity to 0 (color) and back |

### Camera movement modes:
* 2D
* 3D-Rotation (3 axes)
* 3D-Translation (3 axes)

| key  | 2D | 3D-T | 3D-R |
| ---- | ----- | --- | --- |
|   w   |   translate up     |  move forward   | tilt up |
|   s   |   translate down   |  move backward  | tilt down |
|   a   |   translate left   |  move left      | turn left |
|   d   |   translate right  |  move right     | turn right |
|   q   |   rotate ccw       |  move up        | rotate ccw |
|   e   |   rotate cw        |  move down      | rotate cw |

Move in 3D is always followed by reprojection - any changes to current frame will be lost!
The transformation is wrt. the front camera (0).

