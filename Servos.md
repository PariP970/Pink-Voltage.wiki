# Servos in FTC
## What Is a Servo?

A servo is a motor designed to move to a specific position rather than spin freely. In FTC, servos are used for precise, repeatable movements like opening claws, flipping arms, or deploying mechanisms.

## Servo vs DC Motor (Key Difference)
Servo

Moves to a position between 0.0 and 1.0

Holds its position automatically

Best for small, precise movements

Does not use encoders in code

DC Motor

Spins continuously

Controlled by power (-1.0 to 1.0)

Requires encoders for precise positioning

Best for large or high-load mechanisms

Rule of thumb:
If you need positions, use a servo.
If you need continuous rotation or power, use a DC motor.

## Types of Servos in FTC
Standard Servo

Moves to a specific angle

Controlled using setPosition()

Most common servo type in FTC

Continuous Rotation Servo (CRServo)

Spins continuously like a motor

Controlled using setPower()

Does not move to positions

CRServos are treated differently in code.

## Hardware Configuration

Before coding:

Plug the servo into a servo port on the Control Hub or Expansion Hub

Name it in the Robot Controller configuration

Example name:

clawServo


The name must match exactly in code.

## Declaring a Servo in Code
`Servo claw;`

``` java
@Override
public void runOpMode() {
    claw = hardwareMap.get(Servo.class, "clawServo");
}
```

## Setting Servo Position

Servo positions range from 0.0 to 1.0.

``` java
claw.setPosition(0.0);  // one end
claw.setPosition(0.5);  // middle
claw.setPosition(1.0);  // other end

```


Positions correspond to angles, but the exact angle depends on the servo.

## Using Gamepad Buttons to Control a Servo
```jjava
if (gamepad1.a) {
    claw.setPosition(1.0); // open
} else if (gamepad1.b) {
    claw.setPosition(0.0); // close
} 
```


This is the most common servo control pattern in FTC.

## Servo Direction

If a servo moves backward:

```java
claw.setDirection(Servo.Direction.REVERSE);
```


This flips the position direction.

Setting Servo Ranges (Recommended)

Limit servo movement to protect hardware.

```java
claw.scaleRange(0.2, 0.8);
```


Now:

0.0 maps to 0.2

1.0 maps to 0.8

This prevents over-rotation and stripping gears.

Continuous Rotation Servo (CRServo)
## Declaring a CRServo
```java
CRServo intake;
@Override
public void runOpMode() {
    intake = hardwareMap.get(CRServo.class, "intakeServo");
}
```

## Controlling a CRServo

Power range: -1.0 to 1.0
```java
intake.setPower(0.6);   // forward
intake.setPower(-0.6);  // reverse
intake.setPower(0.0);   // stop
```


CRServos behave like DC motors but do not support encoders.

## Common Servo Mistakes

* Using setPower() on a standard servo

* Using setPosition() on a CRServo

* Not limiting servo range

* Expecting exact angles without calibration

* Forgetting to reverse direction in code

* Best Uses for Servos

* Use standard servos for:

* Claws and grippers

* Flippers and gates

* Latches and locks

* Small articulated arms

* Use CRServos for:

* Intakes

* Rollers

* Low-load continuous motion

## Servo Best Practices

* Always test positions slowly

* Set safe limits with scaleRange()

* Use constants for positions

* Do not force servos mechanically

## Example Servo Constants (Best Practice)
```java
public static final double CLAW_OPEN = 1.0;
public static final double CLAW_CLOSED = 0.0;
```


This makes code easier to read and tune.

## Quick Servo Checklist

* Correct servo type declared

* Name matches configuration

* Direction verified

* Range limited

* Positions tested safely

* Next good wiki pages:

* Sensors (distance, touch, IMU)

* Gamepads and input handling

* Drivetrain examples

* Encoders deep dive

* Autonomous structure