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
