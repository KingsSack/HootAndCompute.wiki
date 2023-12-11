# What are Vision Portals?
[[Vision Portals]] are a programming term in the FTC SDK that represents the software for a webcam connected a [[Control Hub]]
## Uses
[[Vision Portals]] can be used for two things:
- Object Detection using the `TfodProcessor`
- April Tags using the `AprilTagProcessor`
## Examples
The vision portal object detection utilizes tensor flow lite software. You can use [[Vision Portals]] to detect pixels, April Tags, or your own `tflite` model!

To create a `VisionPortal` first, create a processor
### AprilTagProcessor:
```java
// Create the AprilTag processor the easy way
aprilTag = AprilTagProcessor.easyCreateWithDefaults();
```
### TfodProcessor:
```java
// Create the TensorFlow processor the easy way
tfod = TfodProcessor.easyCreateWithDefaults(); // This will be able to detect pixels
```
After creating your processor, add it to a `VisionPortal`
```java
visionPortal = VisionPortal.easyCreateWithDefaults(
	hardwareMap.get(WebcamName.class, "Webcam 1"),
	tfod // Change this to your processor
);
```
>[!Caution]
>This will only work if a webcame is plugged into your [[Control Hub]], if you are using a phone as your [[Control Hub]] you can use this: `BuiltinCameraDirection.BACK` instead of `hardwareMap.get(WebcamName.class, "Webcam 1")`
### Double Vision
You can use Double Vision to detect using a `TfodProcessor` and `AprilTagProcessor` with just one `VisionPortal`
```java
void init() {
	tfod = new TfodProcessor.Builder()
			.setModelFileName(TFOD_MODEL_NAME)
			.setModelLabels(LABELS)
			.setIsModelQuantized(true)
			.setIsModelTensorFlow2(true)
			.setModelInputSize(300)
			.setModelAspectRatio(16.0 / 9.0)
			.build();
	tfod.setMinResultConfidence(0.8f);

	aprilTag = AprilTagProcessor.easyCreateWithDefaults();

	visionPortal = new VisionPortal.Builder()
			.setCamera(hardwareMap.get(WebcamName.class, "Webcam 1"))
			.addProcessors(tfod, aprilTag)
			.build();
}
```
>[!Caution]
>This examples doesn't use `easyCreateWithDefaults()` for the `TfodProcessor` so you will have to provide your own `tflite` model
## Example of Using a Vision Portal
```java
package org.firstinspires.ftc.teamcode;

import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
import org.firstinspires.ftc.robotcore.external.hardware.camera.WebcamName;
import org.firstinspires.ftc.vision.VisionPortal;
import org.firstinspires.ftc.vision.apriltag.AprilTagDetection;
import org.firstinspires.ftc.vision.apriltag.AprilTagProcessor;

import java.util.List;

@TeleOp(name = "AprilTagProcessor", group = "Examples")
public class ConceptAprilTagEasy extends LinearOpMode {

	// Variables for our vision portal
    private AprilTagProcessor aprilTag;
    private VisionPortal visionPortal;

    @Override
    public void runOpMode() {
	    // Initialize the vision portal
        initAprilTag();

        // Wait for the DS start button to be touched
        telemetry.addData("DS preview on/off", "3 dots, Camera Stream");
        telemetry.addData(">", "Touch Play to start OpMode");
        telemetry.update();
        waitForStart();

        if (opModeIsActive()) {
            while (opModeIsActive()) {
				// Look for April Tags
                telemetryAprilTag();
                telemetry.update();

                // Share the CPU
                sleep(20);
            }
        }

        // Disable vision portal when camera is no longer needed
        visionPortal.close();
    }

    private void initAprilTag() {
        // Create the AprilTag processor the easy way
        aprilTag = AprilTagProcessor.easyCreateWithDefaults();

        // Create the vision portal the easy way
		visionPortal = VisionPortal.easyCreateWithDefaults(
			hardwareMap.get(WebcamName.class, "Webcam 1"),
			aprilTag
		);
    }

    private void telemetryAprilTag() {
	    // Create a list of detected objects
        List<AprilTagDetection> currentDetections = aprilTag.getDetections();
        telemetry.addData("# AprilTags Detected", currentDetections.size());

        // Step through the list of detections and display info for each one
        for (AprilTagDetection detection : currentDetections) {
            if (detection.metadata != null) {
                telemetry.addLine(String.format("\n==== (ID %d) %s", detection.id, detection.metadata.name));
                telemetry.addLine(String.format("XYZ %6.1f %6.1f %6.1f  (inch)", detection.ftcPose.x, detection.ftcPose.y, detection.ftcPose.z));
                telemetry.addLine(String.format("PRY %6.1f %6.1f %6.1f  (deg)", detection.ftcPose.pitch, detection.ftcPose.roll, detection.ftcPose.yaw));
                telemetry.addLine(String.format("RBE %6.1f %6.1f %6.1f  (inch, deg, deg)", detection.ftcPose.range, detection.ftcPose.bearing, detection.ftcPose.elevation));
            } else {
                telemetry.addLine(String.format("\n==== (ID %d) Unknown", detection.id));
                telemetry.addLine(String.format("Center %6.0f %6.0f   (pixels)", detection.center.x, detection.center.y));
            }
        } 

        // Add "key" information to telemetry
        telemetry.addLine("\nkey:\nXYZ = X (Right), Y (Forward), Z (Up) dist.");
        telemetry.addLine("PRY = Pitch, Roll & Yaw (XYZ Rotation)");
        telemetry.addLine("RBE = Range, Bearing & Elevation");
    }

}
```