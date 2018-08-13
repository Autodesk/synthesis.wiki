Note: This version of the BXDJ file format has been deprecated. The new XML-based version can be found [here](https://github.com/Autodesk/synthesis/wiki/New-XML-Based-BXDJ-File-Format).

## The Layout
- [.....] File Header
- [Int32] Number of nodes
- [.....] Nodes

## The Header
- [UInt8] Revision portion byte.  (Typically indicates backwards compatible changes)
- [UInt8] Revision version byte.  (Backwards compatible changes with few API changes)
- [UInt8] Minor version byte. (Typically indicates beta releases)
- [UInt8] Major version byte. (Typically indicates stable releases)

## Nodes
- [Int32] The ID of the parent node.  -1 means this is an orphan, otherwise it refers to the occurrence number
          in the current file.  (Parent zero is the first node, parent two is the third node, etc...)
- [[UTF-8](UTF-8-String-Structure)] The name of the BXDA Mesh file.
- [[UTF-8](UTF-8-String-Structure)] The complete UUID for the node, to check if two nodes in separate files 
          are based on the same object.
- [.....] Joint Information (Only if this node isn't an orphan)

## Joint Information
- [UInt8] The [joint type](File-Format-Enums#skeletal-joint-types)
- [.....] Joint-type specific data...
- [UInt8] Joint driver flag.  If zero this joint has no driver, otherwise it has a driver.
- [.....] Joint driver data.  (Only if this joint has a driver)
- [Int32] Sensor count
- [.....] Robot Sensors

### Joint Driver
- [UInt8] The [driver type](File-Format-Enums#joint-driver-types)
- [Int16] Primary port
- [Int16] Secondary port
- [Flt32] Lower drive limit
- [Flt32] Upper drive limit
- [Int32] Number of Joint Driver Metadata elements
- [.....] Joint Driver Metadata elements

#### Joint Driver Metadata
- [Uint8] The [metadata type](File-Format-Enums#joint-driver-metadata-types)
- [.....] Metadata type specific data...

## Robot Sensor
- [UInt8] The [sensor type](File-Format-Enums#robot-sensors-types)
- [Int16] Output module number
- [Int16] Output port number
- [.....] The equation used to convert from position to raw sensor value
   * [Int32] Number of coefficients
   * [.....] Polynomial coefficients.  The sum of these elements give the converted value.
      * [Flt32] Polynomial coefficient. segment = coefficient * rawValue ^ index
- [UInt8] Use the secondary value source if not zero, otherwise use the primary source.