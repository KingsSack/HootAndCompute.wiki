# Object-Oriented
Hoot and Compute uses an object-oriented programming model, focused around three abstract classes
1. [[OpMode]]/[[LinearOpMode]]
2. [[Robot]] (Custom)
3. [[Attachment]] (Custom)
# OpModes
OpModes are the scripts that control the robot
>Location: `org.firstinspires.ftc.teamcode`

Each OpMode should have:
- A robot
- An init phase
- A loop phase
## Example
```kotlin
package org.firstinspires.ftc.teamcode

import com.qualcomm.robotcore.eventloop.opmode.OpMode
import com.qualcomm.robotcore.eventloop.opmode.TeleOp
import org.firstinspires.ftc.teamcode.robots.Fredrick

@TeleOp(name = "El Manual", group = "Competition")
class ElManual : OpMode() {
    // Choose active robot
    private val robot = Fredrick()

    // Initialize
    override fun init() {
        robot.init(hardwareMap)
    }

    // Loop
    override fun loop() {
        // Drive
        robot.drive(gamepad1)
    }
}
```
# Robots
Robots are used to define a different robot in the real world, with its currently connected devices
>Location: `org.firstinspires.ftc.teamcode.robots`

Robots can have:
- Motors
- Sensors
- Attachments
## Example
```kotlin
package org.firstinspires.ftc.teamcode.robots

import com.qualcomm.robotcore.hardware.DcMotor
import com.qualcomm.robotcore.hardware.DcMotorSimple
import com.qualcomm.robotcore.hardware.Gamepad
import com.qualcomm.robotcore.hardware.HardwareMap
import com.qualcomm.robotcore.util.ElapsedTime
import kotlin.math.abs
import kotlin.math.max

class Fredrick : Robot() {
    // Drive Motors
    private lateinit var leftFrontDrive : DcMotor
    private lateinit var rightFrontDrive : DcMotor
    private lateinit var leftRearDrive : DcMotor
    private lateinit var rightRearDrive : DcMotor

    // Attachments

    // Runtime
    val runtime = ElapsedTime()

    // Initialize
    override fun init(hardwareMap: HardwareMap) {
        // Drive Motor init
        rightFrontDrive = hardwareMap.get(DcMotor::class.java, "MotorRF")
        leftFrontDrive = hardwareMap.get(DcMotor::class.java, "MotorLF")
        rightRearDrive = hardwareMap.get(DcMotor::class.java, "MotorRR")
        leftRearDrive = hardwareMap.get(DcMotor::class.java, "MotorLR")

        // Direction
        leftFrontDrive.direction = DcMotorSimple.Direction.REVERSE
        leftRearDrive.direction = DcMotorSimple.Direction.REVERSE

        // Attachments init
    }

    // Drive
    fun drive(gamepad: Gamepad) {
        // Drive
        val x : Float = gamepad.left_stick_x
        val y : Float = -gamepad.left_stick_y
        val rx : Float = gamepad.right_stick_x

        // Power
        var rfPower : Double = (y - x - rx).toDouble()
        var lfPower : Double = (y + x + rx).toDouble()
        var rrPower : Double = (y + x - rx).toDouble()
        var lrPower : Double = (y - x + rx).toDouble()

        // Normalize
        val maxPower : Float = max(1.toFloat(), (abs(x) + abs(y) + abs(rx)))
        rfPower /= maxPower
        lfPower /= maxPower
        rrPower /= maxPower
        lrPower /= maxPower

        // Slow mode
        if (gamepad.right_bumper) {
            rfPower *= 0.5
            lfPower *= 0.5
            rrPower *= 0.5
            lrPower *= 0.5
        }

        // Set power
        rightFrontDrive.power = rfPower
        leftFrontDrive.power = lfPower
        rightRearDrive.power = rrPower
        leftRearDrive.power = lrPower
    }
}
```
# Attachments
Attachments add different functionality to a robot
>Location: `org.firstinspires.ftc.teamcode.attachments`

Attachments must include:
- An init function
## Example
```kotlin
package org.firstinspires.ftc.teamcode.attachments

class Test : Attachment() {
    override fun init() {
        TODO("Not yet implemented")
    }
}
```