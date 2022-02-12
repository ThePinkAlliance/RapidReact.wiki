### Links
[Falcon 500 Docs](https://robotics.choate.edu/wp-content/uploads/2020/01/Falcon500UserGuide-20191101.pdf)

### `.drive(ChassisSpeeds speed)`
This method requires `ChassisSpeeds` as the argument this will set the drivetrain speed to the specified speeds.

#### Example
[Chassis Speed Docs](https://docs.wpilib.org/en/stable/docs/software/kinematics-and-odometry/intro-and-chassis-speeds.html)
```java
Base m_base = new Base();
ChassisSpeeds speed = new ChassisSpeeds(0, 0, 0);

m_base.drive(speed);
```

### `.setStates(SwerveModuleState[] states)`
This method will set all the swerve pod's states to the provided `SwerveModuleState` array.

#### Example
[Swerve Drive Kinematics Docs](https://docs.wpilib.org/en/stable/docs/software/kinematics-and-odometry/swerve-drive-kinematics.html)
```java
// Locations for the swerve drive modules relative to the robot center.
Translation2d m_frontLeftLocation = new Translation2d(0.381, 0.381);
Translation2d m_frontRightLocation = new Translation2d(0.381, -0.381);
Translation2d m_backLeftLocation = new Translation2d(-0.381, 0.381);
Translation2d m_backRightLocation = new Translation2d(-0.381, -0.381);

// Creating my kinematics object using the module locations
SwerveDriveKinematics m_kinematics = new SwerveDriveKinematics(
  m_frontLeftLocation, m_frontRightLocation, m_backLeftLocation, m_backRightLocation
);

ChassisSpeeds speed = new ChassisSpeeds(0, 0, 0);
Base m_base = new Base();

SwerveModuleState[] moduleStates = kinematics.toSwerveModuleStates(speeds);
m_base.setStates(states);
```

### `.getChassisSpeeds()`
returns `ChassisSpeeds` class with the `vx`, `vy`, `omega` data

#### Example
```java
ChassisSpeeds currentSpeeds = m_base.getChassisSpeeds();
```

### `.resetOdometry(Pose2d pose)`
the reset odometry class is useful for resetting current position to a desired one before autonomous run's or for path's that require the current robot position being reset.

[Wpilib geometry classes](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/geometry/pose.html?highlight=pose2d)

#### Example
```java
Pose2d startPose = new Pose2d(x, y, new Rotation2D(0));

m_base.resetOdometry(startPose)
```

### `.getPose()`
This returns the current x, y and rotation of the robot in a `Pose2d` class.

#### Example
```java
Pose2d robotPose = m_base.getPose();

robotPose.getX();
robotPose.getY();
robotPose.getRotation();
```