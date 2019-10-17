# Drivetrain Modules
Many drivetrain programs can become complex as different features are added to meet a team's needs. Drivetrain modules simplify a team's drivetrain code while still adding the needed complexity. Modules can be installed into a ModularDrivetrain instance and currently only work for arcade driving. 

## ModularDrivetrain
The modular drivetrain is a wrapper around a DifferentialDrivetrain which allows a drivetrain to install modules. All modules are run, in the order that they are installed, when the ModularDrivetrain.arcade() method is called. 

A modular drivetrain can be created with the following code:
```java
DifferentialDrive differentialDrive = /* Create a differential drive here */;
ModularDrivetrain drivetrain = ModularDrivetrain.from(differentialDrive);
```

Modules can be added to the drivetrain using the ModularDrivetrain.setModules() method.
```java
drivetrain.setModules(
   powerModule,
   stabilityModule,
   pathFollowingModule
);
```

## Available modules
There are several premade modules based on the code developed by FRC Team 5112. All the modules have been tested to verify that they perform correctly and efficiently.

### Power Efficiency
The power efficiency module ramps up/down the drivetrain to avoid large current spikes which draw unnecessary power and could even lead to a brownout on the Roborio.

```java
double zeroToFullForwardSeconds = 0.5;
double zeroToFullTurnSeconds = 0.5;
DriveModule powerModule = new PowerEfficiency(zeroToFullForwardSeconds, zeroToFullTurnSeconds);
```

### Stability
The stability module corrects the rotational drift of a drivetrain using a gyroscope. This can be used if you see that your robot should be driving straight but is going to the left or right. This module can also be used to drive straight over obstacles or when being hit by another robot. 

```java
double strength = 0.02; // Between 0 and 1
double settlingTime = 0.5; // The settling time in seconds
Gyro gyro = /* Get your robot's gyroscope */
DrivetrainModule stabilityModule = new StabilityModule(gyro, strength, settlingTime);
```

The strength determines how much the robot will move to correct drift. 

The settling time can be used to allow the robot to come to a complete stop when the drive turns it and then stops before setting the new heading. This value represents the time to wait after the driver stops turning to begin correcting the drift. 
