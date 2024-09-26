# What is a LinearOpMode?
A LinearOpMode includes a function called `runOpMode()` that is called only once
## Examples
To use a `LinearOpMode` start by extending `LinearOpMode` at the top of your java class
```java
public class AutoMoose extends LinearOpMode { ... }
```
>[!caution]
>Remember to use `@Autonomous(name="name")` above your class

 Compared to regular OpModes, LinearOpModes only override `runOpMode()`
 ```java
@Override
public void runOpMode() { ... }
```
Inside your `runOpMode()` function make sure to include a `waitForStart();` Anything before this will occur during the init stage and anything after will occur after start is pressed.
```java
// Init phase
waitForStart();
// Run phase
```
After waiting for start you can create your tick loop (a loop that will be called every tick.) You can do this with a while loop and the bool `opModeIsActive()`
```java
while (opModeIsActive()) { ... }
```
## Example of a LinearOpMode:
<details>
<summary>Java</summary>

```java
package org.firstinspires.ftc.teamcode;

// Import required dependencies
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;  
import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.hardware.HardwareDevice;  
import com.qualcomm.robotcore.hardware.IMU;

@Autonomous(name = "Auto Example", group = "Autonomous")  
public class AutoMoose extends LinearOpMode {

	// Declare the connected devices
	private HardwareDevice robot;
	private IMU imu;

	// Declare constants
	final double SPEED = 1.0;

	@Override
	public void runOpMode() {
		// Code will run when init is played
		
		waitForStart();
		
		// Code will run after start is pressed
		
		while (opModeIsActive()) {
			// Code will run until the Autonomous period is up
		}
	}
	
}
```
</details>

<details>
<summary>Kotlin</summary>

```kotlin
// Import required dependencies
@Autonomous(name = "Auto Example", group = "Autonomous")
class AutoMoose : LinearOpMode() {
    // Declare the connected devices
    private val robot: HardwareDevice? = null
    private val imu: IMU? = null

    // Declare constants
    val SPEED: Double = 1.0

    override fun runOpMode() {
        // Code will run when init is played

        waitForStart()


        // Code will run after start is pressed
        while (opModeIsActive()) {
            // Code will run until the Autonomous period is up
        }
    }
}
```
</details>