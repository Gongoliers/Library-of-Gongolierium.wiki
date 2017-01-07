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

while(armMovementUpAllowed.isTriggered()){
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

## JoystickTransformer
The JoystickTransformer class contains several static methods which can be used to transform the joystick values to get smoother control over the robot. 

### Sensitivity
The sensitivity of the joystick determines how sudden slight movements of the joystick are. Sensitivity is defined on the range [0, Inf) where 0 is no sensitivity (no movement) and greater values mean the robot will get to full speed quicker. Sensitivities less than 1 will set the limit the max speed of the robot to the sensitivity passed in.

Sensitivity of 0.5

![](https://github.com/Gongoliers/Library-of-Gongolierium/blob/master/images/joystickTransformerSensitivity0.5.png)

### Power
Adjusting the power of the joystick will give different sensitivities at different speeds. For example, powers less than 1 will have higher sensitivity with low speeds, and lower sensitivities with high speeds. Powers greater than 1 will provide lower sensitivities at low speeds and higher sensitivities for high speeds. Powers greater than 1 are good for applications in which the robot must have fine control in low speeds but higher sensitivity in normal operations.

Power of 2

![](https://github.com/Gongoliers/Library-of-Gongolierium/blob/master/images/joystickTransformerPower2.png)

### Deadzones
There are 3 types of deadzones provided in the JoystickTransfomer class: deadzone (axial), radial deadzone, and scaled radial deadzone. The axial deadzone is the most common deadzone, and it just silences (sets to 0) a value that is between +/- threshold. The radial deadzone accepts an x and y value from the joystick and will silences values in which the magnitude of the input is less than the threshold. The scaled radial deadzone does the same as the radial deadzone, except it will scale the resulting good zone from 0 to +/- 1 instead of +/- threshold to +/- 1. Deadzones are useful to prevent movement from noise or slight movements of a joystick.

Deadzone of 0.1

![](https://github.com/Gongoliers/Library-of-Gongolierium/blob/master/images/joystickTransformerDeadzone0.1.png)

Radial deadzone of 0.1

![](https://github.com/Gongoliers/Library-of-Gongolierium/blob/master/images/joystickTransformerRadialDeadzone0.1.png)

# Camera
The Library of Gongolierium provides a complete camera framework for detecting targets. 

## CameraInterface
The CameraInterface is a generalized representation of a camera's functions which can be used to abstract away the type of camera being used. Currently only the MicrosoftLifeCam is supported, but Axis camera support will be added in the future. For a full breakdown of the functions provided, see the JavaDocs.  

### MicrosoftLifeCam
The MicrosoftLifeCam class implements the CameraInferface and can be used to gain access to the Microsoft LifeCam. This class accepts a port number of the camera, which can be found using the RoboRIO web utility (ex: listed as "cam0", so the port is 0). 
```Java
CameraInterface cam = new MicrosoftLifeCam(0);
```

## Camera
A standardized framework for getting useful information from a CameraInterface. The Camera class uses a Builder pattern (Camera.Builder) which allows you to specify TargetSpecifications, the target and normal exposure and brightness, and whether the target should be outlined. By default, the Camera will begin streaming images to the SmartDashboard using the CameraServer when it is created. You can manually toggle targetMode using this class as well. You can also locate the target using the Camera class both synchronously or asynchronously. 
```Java
Camera camera = new Camera.Builder(new MicrosoftLifeCam(0))
    .addTargetSpecification("High Goal", new HighGoalSpecs()) // more on this further down, but HighGoalSpecs is not a built in class
    .build();

camera.enableTargetMode();

/* The following variables were defined as class instance variables for this class, let's call an instance of this class X
    
    public final Object lock = new Object();
    public TargetReport targetLocation = null;
    public long targetFoundTime = -1;
*/

camera.continuouslyFindTargetAsync("High Goal", 400, (target) -> {
    if (target != null && target.confidence() > 50) {
        synchronized (lock) {
            targetLocation = target;
            targetFoundTime = System.currentTimeMillis();
        }
    }
}).start();

// In another class

synchronized(X.lock){
    // do something with X.targetLocation and x.targetFoundTime
}
```

## TargetSpecifications
A TargetSpecifications instance provides the specs of a target including its height, width, hsv color, and area. The specs are used by the targeting feature of the camera to provide accurate information about the target in the given units.
* As a side note, be sure to keep your units consistent throughout your program. Settle on a common system like metric or US customary and then pick an appropriate unit for each type of measurement (ex: distance will always be in meters). If inconsistent units are used, the Library of Gongolierium may not function as desired. 

You can create TargetSpecifications by implementing its methods. Built in LED color hsv values using retroreflective targets can be found in the LEDColor class. 

## TargetReport
A TargetReport contains information about the target located by the camera which includes: confidence (from 0 to 100 which is how closely did the target match the given specifications), angle (in degrees) to the target from the camera, distance (in the same units as the supplied TargetSpecifications) to the target from the camera, and the aiming coordinates which are the normalized position of the target relative to the center of the image (from -1 to 1). A TargetReport can also be moved relative to any position on the robot using the TargetTF class. More on transforms and the TargetTF class can be found in a later section. 