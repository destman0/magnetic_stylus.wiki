## Magnetic Sensor Reading Algorithm

The algorithm can be divided into 4 major steps:

### 1) Getting the magnetic field of the environment 
When the application is launched, the uncalibrated readings of the magnetic sensor are stored in the buffer. During this time there are already two crucial points. First, the readings must be uncalibrated. If the readings of the sensor are calibrated, they will be constantly auto-adjusting making the whole approach unusable. The second important point is the size of the buffer. The size of 1000 proved to be the most appropriate, even though it requires some time at the beginning of the launch to be filled with values. A smaller buffer size means less accuracy; it is more prone to error. After the buffer is full the averages of the values are calculated for each component of the magnetic sensor readings: X, Y and Z. The values are constantly subtracted from the current readings of the magnetometer thus preventing the natural magnetism component from further affecting the results.

### 2) Transforming magnetic sensor readings to physical coordinates
This step is completely based on the formulas from the paper “Input Techniques to the Surface around a Smartphone using a Magnet Attached on a Stylus”.

[[https://github.com/destman0/magnetic_stylus/blob/master/Image1.png|alt=coordinate diagram]]

_Fig.1 - Coordinate System in the algorithm. Source: [1]._

In this coordinate system, the xy plane corresponds to the plane where the smartphone and the workspace are both located. The point O, origin, is the location of the magnetic sensor. A magnet with the length l is positioned at point A (Xa, Xb, 0) on the xy plane. B (Bx, By, Bz) is the difference between the current readings and terrestrial magnetism component at O.
First, we calculate Br:

[[https://github.com/destman0/magnetic_stylus/blob/master/Image2.png|alt=formula for br]]

Then we use bisection method on the equation

[[https://github.com/destman0/magnetic_stylus/blob/master/Image3.png|alt=bisection method]]

 to obtain the r. When we know the r, we can calculate the actual coordinates of the magnet

[[https://github.com/destman0/magnetic_stylus/blob/master/Image4.png|alt=formula magnet coord]]

It is important to note that this transformation is calculated and applied to the magnetic sensor reading simultaneously, at the time when the application runs.

### 3) Workspace calibration
In order to have reference points in the physical world, the system needs to be calibrated. After the magnetic readings buffer is full and the coordinates conversion is subsequently applied, the next step is a workspace calibration. There are 4 buttons on the screen, each representing the corner of a rectangle. The user moves the magnetic stylus from one corner to another corner in a predefined workspace and then presses the corresponding button on the screen. As a result, having 4 reference points let us calculate the width and height of the workspace. Reasoning for four points: the magnetic field, and subsequently our workspace, is not a perfect rectangle by nature, it is closer to a trapezoid. Though, for our estimation, we take the mean value of the widths of the top and bottom edges and the mean value of heights of the left and right edges. After we have the mean values of width and height of the physical workspace, we obtain the resolution of the screen of the user’s mobile device. After the parameters of the physical workspace and the screen are known the ratio of the screen height to physical workspace height and the ratio of the screen width to physical workspace width are calculated. 

### 4) Displaying the results
At the final step we just combine all the information that we have obtained during the previous steps. We know the current magnetic reading of the sensor and it is being transformed to the coordinates on the XY plane. We know the thresholds of magnetic readings for our workspace, and by comparing our current coordinates to it allows us to estimate the position of the stylus in relation to the workspace. Having ratios of the physical workspace to the screen let us display the circle at a certain position on the screen, which reflects the position of the stylus on the physical workspace.

For the detailed overview of the algorithm please see the flowchart:

[[https://github.com/destman0/magnetic_stylus/blob/master/MagnetStylus.png|alt=flow chart]]

[Link to full resolution image](https://raw.githubusercontent.com/destman0/magnetic_stylus/master/MagnetStylus.png)

## Drawing feature

_TouchEventView.java_ 

The drawing feature in our application is inspired by the implementation by Gabriele Mariotti [4]. The drawing part of the application is done on top of the Bitmap. The Bitmap is always required for the Canvas element. The paint object contains the information about what style of line we want to draw. “MotionEvent.ACTION_DOWN” runs when the user places their finger on to the screen. The drawing begins at this point. “MotionEvent.ACTION_MOVE” tracks the ‘x’ and ‘y’ coordinates of the moving finger and finally “MotionEvent.ACTION_UP” stops the function and the drawing is finished.
Different drawing styles can be selected from the menu in the “MainActivity.java” class and most shapes have a formula for calculating the construction of the shape. For example the circle needs to use ‘calculateRadius’ and the ending coordinates of the corners of the rectangle depend on where they are in relation to the starting corners.

The application code is set up in such a way that the coordinates of the moving magnet can be used as the ‘touch’ coordinates and the Paint object (which contains the line type, thickness and colour information) follows the movement of the magnet while the user presses their finger on the screen.