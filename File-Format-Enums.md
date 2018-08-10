### Skeletal Joint Types
```
public enum SkeletalJointType : byte
{
    DEFAULT = 0,
    ROTATIONAL = 1,
    LINEAR = 2,
    PLANAR = 3,
    CYLINDRICAL = 4,
    BALL = 5
}
```


### Drive Train Types
```
public enum DriveTrainType
    {
        NONE = 0,
        TANK = 1,
        H_DRIVE = 2,
        CUSTOM = 3
    }
```
### Joint Driver Types
```
public enum JointDriverType : byte
{
    MOTOR = 1,
    SERVO = 2,
    WORM_SCREW = 3,
    BUMPER_PNEUMATIC = 4,
    RELAY_PNEUMATIC = 5,
    DUAL_MOTOR = 6,
    ELEVATOR = 7
}
```

### Joint Driver Metadata Types
```
public enum JointDriverMetaType : byte
{
    WHEEL_DRIVER_META = 0,
    PNEUMATIC_DRIVER_META = 1,
    ELEVATOR_DRIVER_META = 1
}
```

### Robot Sensors Types
```
ublic enum RobotSensorType : byte
{
    ENCODER = 0,
    LIMIT = 1,
    POTENTIOMETER = 2,
    LIMIT_HALL = 3,
    ACCELEROMETER = 4,
    MAGNETOMETER = 5,
    GYRO = 6
}
```

### Robot Sensors Connection Types
```
public enum SensorConnectionType : byte
{
    DIO = 0,
    ANALOG = 1,
    SPI = 2,
    I2C = 3,
}
```

### Drive Wheel Types
```
public enum WheelType : byte
{
    NOT_A_WHEEL = 0,
    NORMAL = 1, //As in, not omni or mecanum.
    OMNI = 2,
    MECANUM = 3
}
```

### Wheel Friction Levels

```
public enum FrictionLevel : byte
{
    HIGH = 0,
    MEDIUM = 1,
    LOW = 2
}
```

### PhysicsGroup Collision Types
```
public enum PhysicsGroupCollisionType: byte
{
    NONE = 1,
    MESH = 2,
    BOX = 3
}
```