# Switches
## Switch
One of the core devices in the I/O framework is a Switch. A switch is an input device which can be triggered. All switches contain the method:

```Java
boolean isTriggered()
```

This method specifies when the given switch is active. 

## ResettableSwitch
The ResettableSwitch interface extends Switch to add the following method:
```Java
void reset()
```

This method causes the switch to become inactive (isTriggered() will return false). ResettableSwitches are good for cases when a non-physical switch can hold the state (such as an intake mechanism determining whether it picked up an object). 

## LimitSwitch
A limit switch is a piece of hardware which determines is a lever is open or closed. It is commonly used to determine if a device is at a certain limit (top, bottom, etc.). The LimitSwitch class implements Switch, so it contains the isTriggered method. A LimitSwitch can be created through the following line of code:

```Java
Switch topLimit = new LimitSwitch(0);
```

* Note it is better in most cases to use polymorphism; that is make the variable type the most general type needed (in this case Switch, because LimitSwitch implements Switch) so it will be easier to change the specific type of object in the future. 

## Boolean Switch operations
The Switch interface also contains a default method called invert with the following signature:
```Java
Switch invert()
```

This method will invert the switch; this means the new switch will return false then the old would have returned true, and vice-versa.

The Switch interface also has two static methods (or, and) which create new switches in which either switch needs to be true for the new switch to be true (or) or both switches need to be true for the new switch to be true (and).

```Java
static Switch and(Switch s1, Switch s2)
static Switch or(Switch s1, Switch s2)
```

## Switch example
```Java
Switch topLimit = new LimitSwitch(0);
Switch objectDetection = new LimitSwitch(1);

// Create a switch in which both the topLimit and the objectDetection switches need to be false
Switch armMovementUpAllowed = Switch.and(topLimit.invert(), objectDetection.invert());

while(armMovementUpAllowed){
    // Move arm up
}

// Stop arm, switch was triggered
```

***

# Voltage and Current Sensors
## CurrentSensor and VoltageSensor
The Library of Gongolierium defines two interfaces for getting the current or voltage of a sensor. The methods for each interface are as follows:
```Java
double getCurrent()

double getVoltage()
```

The getCurrent is for the CurrentSensor and the getVoltage is for the VoltageSensor. By themselves, these classes aren't all too useful (you could use the VoltageSensor to adjust speeds based on battery voltage). This is why the following two component types were created. 

## Trip sensors
Trip sensors are Switches which are triggered when the current or voltage exceeds or dips below a threshold. They are useful for implementing safety stops which can stop a motor if the current gets too high or similar applications. There are four different trip sensors and two trip sensor interfaces. There are two different trip sensor types for each the CurrentSensor and VoltageSensor: High and Low. The following is the list of classes:
* CurrentTripSensor
    * HighCurrentSensor
    * LowCurrentSensor
* VoltageTripSensor
    * HighVoltageSensor
    * LowVoltageSensor

```Java
// More on specific current sensors will be presented further in this wiki.
CurrentSensor sensor = new PDPCurrentSensor(0);
CurrentTripSensor safetyStop = new HighCurrentSensor(sensor, 50);

while(!safetyStop.isTriggered()){
    // do something
}
```

## Spike sensors
Spike sensors detect a spike upward or downward in a CurrentSensor or VoltageSensor. Spike sensors can be used to detect unusual activity in voltage or when a load passes through an intake system current sensor (upward spike). Each spike sensor takes its corresponding trip sensor where a high trip sensor is for upward spikes and a low trip sensor is for downward spikes. The spike sensors implement ResettableSwitch and will need to be reset after each spike is detected. 

```Java
CurrentSensor sensor = new PDPCurrentSensor(0);
CurrentTripSensor intakeSensor = new HighCurrentSensor(sensor, 7);
CurrentSpikeSensor boulderDetection = new CurrentSpikeSensor(intakeSensor);

while(!boulderDetection.isTriggered()){
    // intake
}

// stop, boulder passed through current sensor
```

## Built in voltage and current sensors
By default there is one type of current sensor and one type of voltage sensor implemented in the Library of Gongolierium. The built in current sensor is the PDPCurrentSensor. The PDPCurrentSensor takes a PowerDistributionPanel instance and the port of a motor or device to monitor. If no PowerDistributionPanel is provided, the default will be used though issues may occur when creating multiple PDPCurrentSensors that way. The PDPCurrentSensor implements CurrentSensor.
```Java
CurrentSensor sensor = new PDPCurrentSensor(new PowerDistributionPanel(), 0);
sensor.getCurrent();
```

The built in voltage sensor is the BatteryVoltageSensor. The BatteryVoltageSensor monitors the voltage of the main battery on the robot. The BatteryVoltageSensor implements VoltageSensor.
```Java
VoltageSensor battery = new BatteryVoltageSensor();
battery.getVoltage();
```

# Accelerometer based sensors
Accelerometer data in itself is not the most useful in FRC because of the large amount of noise in its readings. However, it does have several applications explained below. 

## Tilt sensor
Accelerometers can detect the tilt of the robot with respect to the ground. This can be used to balance the robot, bracing for impact on a fall, or determine if the robot is on a ramp. The TiltSensor class takes an Accelerometer and it contains a single method, getTilt which returns the tilt in degrees.
```Java
TiltSensor tilt = new TiltSensor(new BuiltInAccelerometer());
tilt.getTilt();
```

## Collision sensor
The collision sensor can be used to determine if the robot has collided with another object on the field. This sensor can be used to prevent further damage upon colliding with something. This sensor takes an Accelerometer and a magnitude threshold in g-forces. This is also a Switch, so it contains the isTriggered method to determine if a collision has occurred. 
```Java
Switch collision = new CollisionSensor(new BuiltInAccelerometer(), 10);

while(!collision.isTriggered()){
    // do something
}

// brace for impact!
```

## Linear and gravitational acceleration sensors
Sometimes it may be useful to detect just the acceleration that the robot is producing rather than having gravity in the picture or vice-versa. This is where the LinearAccelerationSensor and GravitySensor come into play. Both implement Accelerometer, so they return their respective kind of acceleration in the x, y, and z axes in g-forces. Both also take an Accelerometer. 
```Java
Accelerometer builtIn = new BuiltInAccelerometer();
Accelerometer gravity = new GravitySensor(builtIn);
Accelerometer linear = new LinearAccelerationSensor(builtIn);

gravity.getY();
linear.getX();
```

# User input
## EnhancedXboxController
WPILib now supplied an XboxController class, but the EnhancedXboxController contains Buttons for all of the buttons, triggers, and D-Pad directions on the controller, and easier ways to access the analog sticks and vibration. The following is an example usage of the EnhancedXboxController class:
```Java
EnhancedXboxController xbox = new EnhancedXboxController(0);
xbox.LT.whenPressed(new ExampleCommand());
xbox.START.whileHeld(new ExampleCommand2());
xbox.DPAD_UP.whenPressed(new ExampleCommand3());
double trig = xbox.getTrigger(); // gets the combined left and right trigger values
double x = xbox.getLeftX(); // gets the position of the left analog stick along the x axis.
```

See [WPILib ScreenStepsLive](http://wpilib.screenstepslive.com/s/4485/m/13810/l/241904-running-commands-on-joystick-input?id=241904-running-commands-on-joystick-input) for more information on the Button class. 