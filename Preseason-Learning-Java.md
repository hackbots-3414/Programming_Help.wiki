All of the steps below work on Windows 10 and 11, the operating systems on the Hackbots team laptops.  They can also be run at home on a home laptop or desktop.  For a computer that will not be used to drive a robot, only the following are needed (see [Software We Track](https://github.com/hackbots-3414/Programming_Help/wiki/Software-We-Track)):
* Git Bash (Windows, for Linux and Mac, install git from your distribution's software center or download from [https://git-scm.com/](https://git-scm.com/))
* WPILib (download VS Code via the WPILib installer)
* NavX (may prompt you to install a computer-wide Java 8 for using NavX calibration tools, don't need this for "just programming")
* CTRE TalonSRX / TalonFX / Phoenix Tuner for Pneumatics and PDP


# Laptop Setup
1. Ensure all Software We Track is current
1. Setup a directory on your laptop to work from

# Recommended order for exercises
1. [Git and GitHub](https://github.com/hackbots-3414/Programming_Help/wiki/Git-and-GitHub)
1. Main, RobotContainer, println, [Command Framework](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html), looping, SmartDashboard for auton selection
1. DefaultTeleopCommand
1. DriveStraight
1. Turn
1. Driving straighter with tankDrive + left and right encoder comparison
1. Driving straighter with NavX
1. Motion profiling [tools](https://docs.wpilib.org/en/stable/docs/software/pathplanning/system-identification/introduction.html)
1. PID Turn with [NavX example](https://pdocs.kauailabs.com/navx-mxp/examples/rotate-to-angle-2/)
1. [Path Weaver](https://docs.wpilib.org/en/stable/docs/software/pathplanning/index.html)

# Critical Concepts
1. [Git and GitHub](https://github.com/hackbots-3414/Programming_Help/wiki/Git-and-GitHub)
1. Java basics
1.1 Language
1.1.1 main()
1.1.1 class
1.1.1 visibility modifiers (public vs. private)
1.1.1 inheritance
1.1.1 Methods
1.1.1 control flow (if / then / else)
1.1.1 looping (for / while / do while)
1.1 [Logging](https://github.com/hackbots-3414/Programming_Help/wiki/Logging-Help)
1. Unit tests
1. [Command Framework](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html)
1. Controller Inputs (Joystick, XBoxController)
1. Sensor Inputs (IR, Encoder, Pigeon2)
1. LED Outputs
1. Motor Outputs