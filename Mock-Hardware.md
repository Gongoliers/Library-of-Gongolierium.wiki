Mock hardware allows teams to test their robot code using unit tests on their development machine.

## Unit Testing for FRC
You can use JUnit to conduct unit testing of your robot code by adding the following dependency to your `build.gradle` file:

```Gradle
dependencies {
    ...
    testCompile group: 'junit', name: 'junit', version: '4.12'
}
```

Create unit tests in the src/test/java directory (see the structure of this project as an example). You can execute tests using the gradle `test` task.

When creating subsystems, you should use the concept of dependency injection, which means you will use the constructor of subsystems to pass in the needed hardware. 

Example:
```Java
ExampleSubsystem subsystem = new ExampleSubsystem(speedControllerLeft, speedControllerRight);
```

This practice will allow you to easily replace the actual hardware with mock hardware in your unit tests.

## Using Mock Hardware Components
The mock hardware components provided by this library are derived from standard WPILib interfaces in most cases, but may also be based on interfaces provided by this library. 

Using the subsystem created in the previous section, we can exchange the speed controllers for mock speed controllers to test our code.

```Java
MockSpeedController leftController = new MockSpeedController();
MockSpeedController rightController = new MockSpeedController();

ExampleSubsystem subsystem = new ExampleSubsystem(leftController, rightController);
```

We can then conduct tests on the subsystem by viewing our speed controllers.

```Java
...
subsystem.forward(1.0);

assertEquals(1.0, leftController.get(), 0.0001); // View JUnit documentation for assertions docs
assertEquals(1.0, rightController.get(), 0.0001);
...
```

### Input
Sensors work in similar ways to output devices such as the speed controllers in the example above. You can use the set methods provided in the mock components to set the input of the sensors.

Example:
```Java
MockGyro gyro = new MockGyro();
gyro.setAngle(12);
assertEquals(12, gyro.getAngle(), 0.0001);
```