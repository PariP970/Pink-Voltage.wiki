# Vision in FTC
What Is Vision?

Vision allows the robot to see targets using a camera and process that data in code.

FTC teams typically use:

## Limelight
* Webcam with OpenCV

Limelight (FTC Vision Camera)
What Limelight Does Well

Target detection
* Angle offsets
* AprilTags
* Low setup time
* Basic Limelight Data Flow
* Camera detects target
* Limelight calculates offset
* Code reads values
* Robot reacts (often with PID)

Example: Reading Horizontal Offset
```java
double tx = limelight.getTx(); // horizontal offset
```


Typical uses:

* Auto-aligning to a goal
* Turret tracking
* Strafe correction

Best practice:

* Always check if a target exists before using data

## Webcam + OpenCV
When to Use a Webcam

Custom detection

Color pipelines

Complex logic

Typical Setup

Webcam

OpenCV pipeline

VisionPortal

High-level flow:
Camera frame → pipeline → result → robot action

**Webcams require more setup but offer more flexibility.**

Vision + Control Loops

Vision is often combined with:

*  PID
*  Encoder control
*  IMU correction

Example concept:

1. Vision gives error
2. PID calculates correction
3. Motor power is adjusted
4. This will connect directly to your PID and mecanum sections.