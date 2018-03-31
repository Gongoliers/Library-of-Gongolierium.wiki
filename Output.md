# Motor

The Motor class builds upon the SpeedController class in WPILib. This class adds the ability for voltage compensation (controlling motors based on voltage rather than PWM) and following capabilities (motors will stay in sync with the value of other motors).

## Voltage compensation

When developing closed looped systems, it may be important to be able to specify the voltage of a motor rather than the PWM. This is because as the battery is used the voltage will decrease, and the power given to the motor will vary with PWM. By compensating for voltage, you can ensure that a system designed to be powered at 10 Volts will stay at 10V until the battery can no longer supply that much voltage. Team 254 recommends that closed loop control systems should be designed to operate at a constant 8-9V to handle low battery states and unexpected loads. 

The following is an example of voltage control of a motor in Java:

```Java
// Create a motor
SpeedController speedController = new VictorSP(0);
Motor motor = new Motor(speedController);

// This is the standard PWM control
// At 12V this will operate at about 6V, but if the battery drops to 10V it will operate at about 5V
motor.setPWM(0.5);

// Set the voltage, this will remain constant unless the battery drops lower than 6V (assuming called in a loop or execute block)
motor.setVoltage(6);
```

## Following modes

Sometimes it is useful for motors to be kept in sync. For example, drivetrain motors on the same side will need to have the same output value if it is a tank drive setup. 

The following is an example of motor following in Java:

```Java
// Create some motors
SpeedController speedController = new VictorSP(0);
Motor motor = new Motor(speedController);

SpeedController speedController2 = new VictorSP(1);
Motor motor2 = new Motor(speedController2);

// The second motor will now reflect the state of the first motor
motor2.follow(motor);

// Setting the voltage of the first motor will implicitly set the voltage of the second to 7V backward.
// Note: you do not have to specify the direction, making the voltage -7 is equivalent to the following line.
motor.setVoltage(7, IMotor.Direction.Backward);
```

# Piston
The Piston class builds upon the Solenoid class in WPILib by renaming methods to something more suitable and allowing the class to be easily tested without a robot.

## Extend and retract

Here is an example of extending and retracting a piston in Java:

```Java
FRCSolenoid solenoid = new FRCSolenoid(0);
Piston piston = new Piston(solenoid);

// Extend
piston.extend();
piston.isExtended(); // This is true

// Retract
piston.retract();
piston.isRetracted(); // This is true
```