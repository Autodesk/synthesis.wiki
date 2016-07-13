# Adding New Joints
## Adding to the Simulator API
1. Add the joint type to the SkeletalJointType Enum inside the [SkeletalJoint_Base.cs](https://git.autodesk.com/searsa/Aardvark/blob/master/SimulatorFileIO/Joints/SkeletalJoint_Base.cs#L7-10) file.
2. Create a new joint class in SimulatorAPI/Joints/ that inherits from SkeletalJoint_Base class to represent your new joint type.  Make sure all abstract methods are implemented, and getJointType() returns the enum created in #1.
3. Add your new joint type to the BaseSkeletalJointFactory inside of [SkeletalJoint_Base.cs](https://git.autodesk.com/searsa/Aardvark/blob/master/SimulatorFileIO/Joints/SkeletalJoint_Base.cs#L17-28) 
4. Setup the allowed drivers for the joint type inside of [JointDriver.cs's](https://git.autodesk.com/searsa/Aardvark/blob/master/SimulatorFileIO/Joints/JointDriver.cs#L23-35) getAllowedDrivers.

## Adding to the Inventor Plugin
1. Add the new joint's implementation inside of JointResolver-Rev2/SkeletalStructure.  It should inherit from the base joint type you created in the API, support a constructor taking a parenting CustomRigidGroup and CustomRigidJoint, and a static function "is[Type]Joint(CustomRigidJoint)" that returns a boolean indicating if the joint is the correct type.
2. Add the joint to the SkeletalJoint implementation factory in [SkeletalJoint.cs's](https://git.autodesk.com/searsa/Aardvark/blob/master/JointResolver-Rev2/SkeletalStructure/SkeletalJoint.cs#L64-71) create(CustomRigidJoint, CustomRigidGroup) function.