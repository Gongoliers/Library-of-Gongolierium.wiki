# Simple path following
The Library of Gongolierium supports creating a simple path consisting of straightaways and point rotations. These simple paths require less accuracy than smooth path following. Your robot should be equiped with encoders and a gyro/IMU.  

## Creating a Path
A `Path` is the basic component of path following and can be created as follows:

```Java
Path path = new Path(Robot.drivetrain); // The drivetrain subsystem is given to the path
path.addStraightAway(40); // The units are the same as the output from the encoders
path.addRotation(90); // Rotation is in degrees and represents a point rotation (positive is clockwise)
path.addStraightAway(20);
```

## Following a Path
Once a `Path` is created, it can be followed using the `FollowPathCommand` as follows:

```Java
Command cmd = new FollowPathCommand(path);
... // Run the command or put it in a command group
```

# Motion Profiling
Motion profiling allows for smooth, quick, and repeatable movements of robot subsystems such as elevators, drivetrains, etc.

## Understanding the parameters of a motion profile controller
- kp: The proportional feedback constant helps control the position of the actuator, and represents the constant which will be multiplied by the positional error.
- ki: The integral feedback constant helps control the sustained error in position, in cases where the robot is having trouble overcoming friction for example.
- kd: The derivative feedback constant helps control the velocity of the actuator, and can be used to slow the movement of an actuator as it approaches its target.
- kffv: The velocity feedforward constant helps estimate the power needed to achieve a certain velocity, and is typically 1 / max velocity. 
- kffa: The acceleration feedforward constant helps estimate the power needed to achieve a certain acceleration. 
- tolerance: The absolute tolerance specifies when the position has reached its target within a small margin of error - a tolerance of 0 would most likely never reach the target position.

## Creating a `MotionProfileController`
Once the parameters are determined (can be fine tuned through testing and experimentation) the motion profile controller can be constructed. 

```Java
MotionProfileController controller = new MotionProfileController(kp, ki, kd, kffv, kffa, tolerance);
```

## Using a motion profile
The current position of the actuator can be determined from a sensor and passed to the controller to calculate the power to give a speed controller. To make smooth profiles, generate a list of positions, velocities, and accelerations to reach the target.

```Java
if (controller.isOnTarget(currentElevatorHeight, ELEVATOR_TOP_POSITION)){
    // The elevator has reached its target position!
} else {
    // The target positions are being looked up (methods not provided) based on a precalculated path (ex. PathWeaver)
    double outputSpeed = controller.calculate(currentElevatorHeight, lookupPosition(time), 
                                              lookupVelocity(time), lookupAcceleration(time));
    motor.set(outputSpeed); 
}
```