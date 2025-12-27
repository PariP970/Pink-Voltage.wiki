```java
package org.firstinspires.ftc.teamcode.opmodes;

import com.arcrobotics.ftclib.command.CommandOpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.IMU;

import org.firstinspires.ftc.teamcode.subsystems.DriveSubsystem;
import org.firstinspires.ftc.teamcode.subsystems.TurretTrackingSubsystem;
import org.firstinspires.ftc.teamcode.subsystems.ShooterSubsystem;
import org.firstinspires.ftc.teamcode.subsystems.IntakeSubsystem;

import org.firstinspires.ftc.teamcode.commands.MechanumDrive;
import org.firstinspires.ftc.teamcode.commands.TurretTrackingCommand;
import org.firstinspires.ftc.teamcode.commands.RunShooter;
import org.firstinspires.ftc.teamcode.commands.RunIntake;

@TeleOp(name = "TeleopCommandBasedTemplate")
public class TeleopTemplate extends CommandOpMode {

    // --- Subsystems ---
    private DriveSubsystem driveSubsystem;
    private TurretTrackingSubsystem turretSubsystem;
    private ShooterSubsystem shooterSubsystem;
    private IntakeSubsystem intakeSubsystem;

    // --- Commands ---
    private RunShooter runShooter;
    private RunIntake runIntakeForward;
    private RunIntake runIntakeReverse;

    @Override
    public void initialize() {

        // --- Drive Initialization ---
        DcMotor frontLeft = hardwareMap.get(DcMotor.class, "FrontLeft");
        DcMotor frontRight = hardwareMap.get(DcMotor.class, "FrontRight");
        DcMotor backLeft = hardwareMap.get(DcMotor.class, "BackLeft");
        DcMotor backRight = hardwareMap.get(DcMotor.class, "BackRight");
        IMU imu = hardwareMap.get(IMU.class, "imu");

        driveSubsystem = new DriveSubsystem(frontLeft, frontRight, backLeft, backRight, imu);
        register(driveSubsystem);

        // Default mecanum drive command
        driveSubsystem.setDefaultCommand(new MechanumDrive(
                driveSubsystem,
                () -> -gamepad1.left_stick_y,      // Forward/backward
                () -> gamepad1.right_stick_x,     // Rotation
                () -> gamepad1.left_stick_x * 1.1 // Strafe adjustment
        ));

        // --- Turret ---
        turretSubsystem = new TurretTrackingSubsystem(hardwareMap);
        register(turretSubsystem);
        turretSubsystem.setDefaultCommand(new TurretTrackingCommand(turretSubsystem)); // auto-track

        // --- Shooter ---
        shooterSubsystem = new ShooterSubsystem(hardwareMap);
        register(shooterSubsystem);
        runShooter = new RunShooter(shooterSubsystem);

        // --- Intake ---
        intakeSubsystem = new IntakeSubsystem(hardwareMap);
        register(intakeSubsystem);
        runIntakeForward = new RunIntake(intakeSubsystem, true);  // forward
        runIntakeReverse = new RunIntake(intakeSubsystem, false); // reverse

        // Start scheduler
        super.run();
    }

    @Override
    public void runLoop() {
        // --- Shooter (Right Trigger) ---
        if (gamepad1.right_trigger > 0.1) {
            if (!runShooter.isScheduled()) runShooter.schedule();
        } else {
            if (runShooter.isScheduled()) runShooter.cancel();
            shooterSubsystem.stop();
        }

        // --- Intake Forward (Left Trigger) ---
        if (gamepad1.left_trigger > 0.1) {
            if (!runIntakeForward.isScheduled()) runIntakeForward.schedule();
        } else {
            if (runIntakeForward.isScheduled()) runIntakeForward.cancel();
            if (!runIntakeReverse.isScheduled()) intakeSubsystem.stop();
        }

        // --- Intake Reverse (Button B) ---
        if (gamepad1.b) {
            if (!runIntakeReverse.isScheduled()) runIntakeReverse.schedule();
        } else {
            if (runIntakeReverse.isScheduled()) runIntakeReverse.cancel();
            if (!runIntakeForward.isScheduled()) intakeSubsystem.stop();
        }

        // Turret tracking runs automatically via default command
    }
}
```