```java
package org.firstinspires.ftc.teamcode.subsystems;

import com.arcrobotics.ftclib.command.SubsystemBase;
import com.qualcomm.hardware.rev.RevHubOrientationOnRobot;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.DcMotorSimple;
import com.qualcomm.robotcore.hardware.IMU;
import org.firstinspires.ftc.robotcore.external.navigation.AngleUnit;

public class DriveSubsystem extends SubsystemBase {

    private final DcMotor frontLeft, frontRight, backLeft, backRight;
    private final IMU imu;

    public DriveSubsystem(DcMotor frontLeft, DcMotor frontRight,
                          DcMotor backLeft, DcMotor backRight, IMU imu) {

        this.frontLeft = frontLeft;
        this.frontRight = frontRight;
        this.backLeft = backLeft;
        this.backRight = backRight;
        this.imu = imu;

        // Motor directions
        frontLeft.setDirection(DcMotorSimple.Direction.REVERSE);
        backLeft.setDirection(DcMotorSimple.Direction.REVERSE);

        // Run using encoders
        frontLeft.setMode(DcMotor.RunMode.RUN_USING_ENCODER);
        frontRight.setMode(DcMotor.RunMode.RUN_USING_ENCODER);
        backLeft.setMode(DcMotor.RunMode.RUN_USING_ENCODER);
        backRight.setMode(DcMotor.RunMode.RUN_USING_ENCODER);

        // Initialize IMU
        imu.initialize(new IMU.Parameters(
                new RevHubOrientationOnRobot(
                        RevHubOrientationOnRobot.LogoFacingDirection.FORWARD,
                        RevHubOrientationOnRobot.UsbFacingDirection.UP
                )
        ));
    }

    // Basic mecanum drive
    public void mecanumDrive(double driveMotion, double turnMotion, double strafeMotion) {
        double speedReducer = 0.5;
        double controlledCap = Math.max(Math.abs(driveMotion) + Math.abs(turnMotion) + Math.abs(strafeMotion), 1);

        frontLeft.setPower(((driveMotion + turnMotion + strafeMotion) / controlledCap) * speedReducer);
        frontRight.setPower(((driveMotion - turnMotion - strafeMotion) / controlledCap) * speedReducer);
        backLeft.setPower(((driveMotion + turnMotion - strafeMotion) / controlledCap) * speedReducer);
        backRight.setPower(((driveMotion - turnMotion + strafeMotion) / controlledCap) * speedReducer);
    }

    // Field-centric mecanum drive
    public void mecanumDriveFieldOri(double driveMotion, double turnMotion, double strafeMotion) {
        double robotHeading = imu.getRobotYawPitchRollAngles().getYaw(AngleUnit.RADIANS);
        double adjStrafe = strafeMotion * 1.1;

        double rotX = adjStrafe * Math.cos(-robotHeading) - driveMotion * Math.sin(-robotHeading);
        double rotY = adjStrafe * Math.sin(-robotHeading) + driveMotion * Math.cos(-robotHeading);

        mecanumDrive(rotY, turnMotion, rotX);
    }

    // Optional: re-initialize IMU
    public void imuInitialization(RevHubOrientationOnRobot revHubOrientationOnRobot) {
        imu.initialize(new IMU.Parameters(revHubOrientationOnRobot));
    }

    // Stop all motors
    public void stop() {
        frontLeft.setPower(0);
        frontRight.setPower(0);
        backLeft.setPower(0);
        backRight.setPower(0);
    }

    // Optional: vision-based adjustments
    public void driveWithVision(double drive, double turn, double strafe, double visionCorrection) {
        mecanumDriveFieldOri(drive, turn + visionCorrection, strafe);
    }
}
```