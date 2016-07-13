### Skeletal Joint Types
```
public enum SkeletalJointType : byte
{
    ROTATIONAL = 1,
    LINEAR = 2,
    PLANAR = 3,
    CYLINDRICAL = 4,
    BALL = 5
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
    DUAL_MOTOR = 6
}
```

### Joint Driver Metadata Types
```
public enum JointDriverMetaType : byte
{
    WHEEL_DRIVER_META = 0,
    PNEUMATIC_DRIVER_META = 1
}
```

### Robot Sensors Types
```
public enum RobotSensorType : byte
{
    LIMIT = 0,
    ENCODER = 1,
    POTENTIOMETER = 2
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