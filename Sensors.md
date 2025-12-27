# # Sensors in FTC
What Is a Sensor?
A sensor lets your robot measure the world. Sensors provide data that your code can react to, instead of guessing.

Common uses:
* Knowing when something is touched
* Measuring distance
* Detecting color or objects
* Knowing robot orientation (angle)

Common FTC Sensors
## 1. Touch Sensor

Detects when something is pressed.

When to use:

* Limit switches
* Zeroing arms or slides
* Detecting contact

Code example:
```java
TouchSensor limit = hardwareMap.get(TouchSensor.class, "limit");

if (limit.isPressed()) {
    motor.setPower(0);
}
```

Common mistakes:

* Forgetting to configure it in the RC
* Using it as an analog sensor (it’s boolean)

## 2. Distance Sensor

Measures distance using light or ultrasonic signals.

When to use:

* Object detection
* Auto alignment
* Stopping at a wall

Code example:
```java
DistanceSensor distance = hardwareMap.get(DistanceSensor.class, "distance");

double cm = distance.getDistance(DistanceUnit.CM);
telemetry.addData("Distance (cm)", cm);

```
Best practice:

* Always check for unreasonable values
* Use ranges, not exact numbers

## 3. Color Sensor

Detects color and light intensity.

When to use:

* Detecting game elements
* Line following (basic)
* Alliance-based decisions

Code example:
```java
ColorSensor color = hardwareMap.get(ColorSensor.class, "color");

int red = color.red();
int blue = color.blue();
```

Tip:

* Lighting conditions matter
* Normalize values if needed

## 4. IMU (Gyro)

Measures robot rotation and orientation.

When to use:

* Turning accurately
* Field-centric driving
* Heading correction

Code example:
```java
IMU imu = hardwareMap.get(IMU.class, "imu");

YawPitchRollAngles angles = imu.getRobotYawPitchRollAngles();
double heading = angles.getYaw(AngleUnit.DEGREES);
```


Common mistakes:

Forgetting to initialize orientation

Mixing degrees and radians