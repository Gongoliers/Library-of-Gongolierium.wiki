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
Trip sensors are Switches which are triggered when the current or voltage exceeds or dips below a threshold. They are useful for implementing safety stops which can stop a motor if the current gets too high or similar applications. There are four different trip sensors and two trip sensor interfaces. Their are two different trip sensor types for each the CurrentSensor and VoltageSensor: High and Low. The following is the list of classes:
* CurrentTripSensor
    * HighCurrentSensor
    * LowCurrentSensor
* VoltageTripSensor
    * HighVoltageSensor
    * LowVoltageSensor

```Java
// More on specific current sensors will be presented further in this wiki.
CurrentSensor sensor = new PDPCurrentSensor(0);
CurrentTripSensor safetyStop = new HighCurrentSensor(sensor, 10);

while(!safetyStop.isTriggered()){
    // do something
}
```