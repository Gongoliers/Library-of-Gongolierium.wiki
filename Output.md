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