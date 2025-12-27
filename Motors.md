[motors.pdf](https://github.com/user-attachments/files/24355159/motors.pdf)
# **Motors in FTC (DC Motors 101)**
## What Is a Motor?
A motor turns electrical energy into motion. In FTC, motors are used to drive wheels, lift arms, spin intakes, and move mechanisms.

## DC vs AC Motors 
DC Motors (Used in FTC)
DC = Direct Current


Powered by batteries


Speed and direction are controlled by changing voltage and polarity


Easy to control with motor controllers


FTC robots use DC motors only.
AC Motors (Not Used in FTC)
AC = Alternating Current


* Powered by wall outlets
* Used in household appliances
* Not allowed or supported in FTC robots


Summary:
 If it plugs into a wall, it does not belong on an FTC robot.

Types of Motors in FTC
DcMotor
Most common FTC motor type


Used for:
* Drivetrains
* Arms
* Slides
* Turrets


Servo / CRServo (Not DC Motors)
Servos move to a position (0–1)


Continuous rotation servos spin continuously


Controlled differently than DC motors



Hardware Configuration (Required Step)
Before coding, motors must be:
Plugged into the Control Hub or Expansion Hub


Named in the Robot Controller configuration


Example motor name:
'leftFront'

The name in code must match exactly.

## Declaring a DC Motor in Code
```java 
DcMotor motor;


@Override
public void runOpMode() {
    motor = hardwareMap.get(DcMotor.class, "motorName");}
```
This tells the program which physical motor you want to control.

## Setting Motor Direction
Motors may spin backward depending on mounting.
```java
motor.setDirection(DcMotor.Direction.FORWARD);
// or
motor.setDirection(DcMotor.Direction.REVERSE);
```

Use this instead of flipping joystick values.

## Setting Motor Power
``` java
Motor power ranges from -1.0 to 1.0.
motor.setPower(0.5);   // forward
motor.setPower(-0.5);  // reverse
motor.setPower(0.0);   // stop
```

## Using Gamepad to Control a Motor
```java
while (opModeIsActive()) {
    motor.setPower(gamepad1.left_stick_y);
}
```

Note: Joysticks are inverted by default.
```java
motor.setPower(-gamepad1.left_stick_y);
```


## Zero Power Behavior
Controls what the motor does when power = 0.
```java
motor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
```

Options:
BRAKE: stops immediately


FLOAT: coasts to a stop


Use BRAKE for arms and slides.

## Encoders (Built Into DC Motors)
Encoders measure how far and how fast a motor turns.
Reset Encoder
```java
motor.setMode(DcMotor.RunMode.STOP_AND_RESET_ENCODER);`
```

## Use Encoder Feedback
```java
motor.setMode(DcMotor.RunMode.RUN_USING_ENCODER);
```


## Moving to a Position (Basic Encoder Use)
```java
motor.setTargetPosition(1000);
motor.setMode(DcMotor.RunMode.RUN_TO_POSITION);
motor.setPower(0.5);
```

The motor will stop when it reaches the target.

## Common Motor Mistakes
Motor name in code does not match configuration


Forgetting to set motor direction


Using RUN_TO_POSITION for everything


Setting power before setting mode


Forgetting to reset encoders



## Quick Motor Checklist
Motor configured and named correctly


Direction set correctly


Zero power behavior chosen


Encoder mode selected if needed


Power capped to protect hardware



## When to Use DC Motors
Use DC motors for:
Continuous rotation


Variable speed


High torque mechanisms


