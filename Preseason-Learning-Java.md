All of the steps below work on Windows 10 and 11, the operating systems on the Hackbots team laptops.  They can also be run at home on a home laptop or desktop.  For a computer that will not be used to drive a robot, only the following are needed (see [Software We Track](https://github.com/hackbots-3414/Programming_Help/wiki/Software-We-Track)):
* Git Bash (Windows, for Linux and Mac, install git from your distribution's software center or download from [https://git-scm.com/](https://git-scm.com/))
* WPILib (download VS Code via the WPILib installer)
* NavX (may prompt you to install a computer-wide Java 8 for using NavX calibration tools, don't need this for "just programming")
* CTRE TalonSRX / TalonFX / Phoenix Tuner for Pneumatics and PDP


# Laptop Setup
1. Ensure all Software We Track is current
1. Setup a directory on your laptop to work from

# Critical Concepts
1. [Git and GitHub](https://github.com/hackbots-3414/Programming_Help/wiki/Git-and-GitHub), [docs.wpilib's Git and GitHub Intro](https://docs.wpilib.org/en/stable/docs/software/basic-programming/git-getting-started.html)
1. [Java basics](https://www.codecademy.com/catalog/language/java)
- Language
- main()
- class
- visibility modifiers (public vs. private)
- inheritance
- Methods
- control flow (if / then / else)
- looping (for / while / do while)
- [Logging](https://github.com/hackbots-3414/Programming_Help/wiki/Logging-Help)
3. [Unit tests](https://junit.org/junit5/docs/current/user-guide/) 
- Note that after adding src/test/java, you may need to run Ctrl-Shift-P Java:Clean Java Language Server Workspace to get the JUnit tests on the vscode classpath
4. [Command Framework](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html)
1. [Controller Inputs (Joystick, XBoxController)](https://docs.wpilib.org/en/stable/docs/software/basic-programming/joystick.html)
1. Sensor Inputs ([IR](https://docs.wpilib.org/en/stable/docs/hardware/sensors/digital-inputs-hardware.html), [Encoder](https://github.com/hackbots-3414/2024_CRESCENDO/blob/main/2024-CRESCENDO/src/main/java/frc/robot/subsystems/Elevator.java#L172), [Pigeon2](https://github.com/CrossTheRoadElec/Phoenix6-Examples/tree/main/java/Pigeon2))
1. [LED Outputs](https://github.com/CrossTheRoadElec/Phoenix5-Examples/tree/master/Java%20General/CANdle)
1. [Motor Outputs](https://api.ctr-electronics.com/phoenix6/release/java/com/ctre/phoenix6/hardware/TalonFX.html#set(double))
1. [Odometry](https://docs.wpilib.org/en/stable/docs/software/kinematics-and-odometry/intro-and-chassis-speeds.html#what-is-odometry)
1. [Swerve Drive](https://v6.docs.ctr-electronics.com/en/stable/docs/tuner/tuner-swerve/index.html)

## Advanced Topics
11. PID
1. [Path Planning](https://pathplanner.dev/home.html)
1. [April Tags](https://docs.photonvision.org/en/latest/docs/apriltag-pipelines/index.html)
1. [Algorithmic thinking / command sequencing](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-compositions.html)
1. [AI Object Detection](https://docs.photonvision.org/en/latest/docs/objectDetection/index.html)
1. [State space and model-based control](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/state-space/state-space-intro.html)