# BXDF Field Properties Format

Note: This version of the BXDF file format has been deprecated. The new XML-based version can be found [here](https://git.autodesk.com/BXD/Aardvark/wiki/New-XML-Based-BXDF-File-Format).

## The Layout
* [.....]   File header.
* [UTF-8]   Field definition ID/name.
* [Int32]   Number of PhysicsGroups.
* [.....]   PhysicsGroup properties.
* [Int32]   Number of Field Nodes.
* [.....]   Node properties.

## The Header
* [UInt8]   Revision portion byte. (Typically indicates backwards compatible changes)
* [UInt8]   Revision version byte. (Backwards compatible changes with few API changes)
* [UInt8]   Minor version byte. (Typically indicates beta releases)
* [UInt8]   Major version byte. (Typically indicates stable releases)

## PhysicsGroup Properties
* [UTF-8]   ID/name of the PhysicsGroup.
* [UInt8]   Type of collision that the PhysicsGroup has.
* [Int32]   Friction value of the PhysicsGroup.
* [Boolean] Determines if PhysicsGroup is dynamic or static.
* [Double]  Mass value of the PhysicsGroup.

## Node Properties
* [UTF-8]   ID/name of the node.
* [UTF-8]   ID/name of parent PhysicsGroup.