# Single Motor Subsystem

This subsystem controls a single motor (like a lift, arm, or turret).

```java
package org.firstinspires.ftc.teamcode.subsystems;

import com.arcrobotics.ftclib.command.SubsystemBase;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.HardwareMap;

public class ArmSubsystem extends SubsystemBase {

    private final DcMotor armMotor;

    // Constructor: initialize hardware
    public ArmSubsystem(HardwareMap hardwareMap) {
        armMotor = hardwareMap.get(DcMotor.class, "armMotor");
        armMotor.setDirection(DcMotor.Direction.FORWARD);
        armMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
    }

    // Set motor power (-1.0 to 1.0)
    public void setPower(double power) {
        armMotor.setPower(power);
    }

    // Stop the motor
    public void stop() {
        armMotor.setPower(0.0);
    }

    // Move to a target using encoders (optional)
    public void moveToPosition(int position, double power) {
        armMotor.setTargetPosition(position);
        armMotor.setMode(DcMotor.RunMode.RUN_TO_POSITION);
        armMotor.setPower(power);
    }
}
```

## How to Use This Subsystem in a Command
```java
package org.firstinspires.ftc.teamcode.commands;

import com.arcrobotics.ftclib.command.CommandBase;
import org.firstinspires.ftc.teamcode.subsystems.ArmSubsystem;

public class MoveArmCommand extends CommandBase {

    private final ArmSubsystem arm;
    private final double power;

    public MoveArmCommand(ArmSubsystem arm, double power) {
        this.arm = arm;
        this.power = power;
        addRequirements(arm); // Prevent other commands from using the same subsystem
    }

    @Override
    public void initialize() {
        arm.setPower(power);
    }

    @Override
    public void end(boolean interrupted) {
        arm.stop();
    }

    @Override
    public boolean isFinished() {
        return false; // Runs until manually stopped
    }
}
```
Notes:

* You can replace armMotor with any single motor mechanism.
* moveToPosition() shows how to use encoder feedback.
* setPower() works for manual control (TeleOp).
* This structure scales easily to multiple motors or sensors.