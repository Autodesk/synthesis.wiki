In the past, the BXDJ file format has been binary.  While binary files are great for being efficient with large amounts of data, they are cumbersome when it comes to backwards-compatibility and features that rely on a tree-like structure of the file.  For these reasons, the BXDJ file is now XML-based.

## BXDJ File Format Specification

Here's the XSD for the current BXDJ file format (v 4.0.0):

```
        <xs:schema xmlns:xs='http://www.w3.org/2001/XMLSchema'>
        
        <!-- definition of simple elements -->
        <xs:element name='ParentID' type='xs:integer'/>
        <xs:element name='ModelFileName' type='xs:string'/>
        <xs:element name='ModelID' type='xs:string'/>
        <xs:element name='X' type='xs:decimal'/>
        <xs:element name='Y' type='xs:decimal'/>
        <xs:element name='Z' type='xs:decimal'/>
        <xs:element name='AngularLowLimit' type='xs:decimal'/>
        <xs:element name='AngularHighLimit' type='xs:decimal'/>
        <xs:element name='LinearStartLimit' type='xs:decimal'/>
        <xs:element name='LinearEndLimit' type='xs:decimal'/>
        <xs:element name='LinearLowLimit' type='xs:decimal'/>
        <xs:element name='LinearUpperLimit' type='xs:decimal'/>
        <xs:element name='CurrentLinearPosition' type='xs:decimal'/>
        <xs:element name='CurrentAngularPosition' type='xs:decimal'/>
        <xs:element name='WidthMM' type='xs:decimal'/>
        <xs:element name='PressurePSI' type='xs:decimal'/>
        <xs:element name='WheelRadius' type='xs:decimal'/>
        <xs:element name='WheelWidth' type='xs:decimal'/>
        <xs:element name='ForwardAsympSlip' type='xs:decimal'/>
        <xs:element name='ForwardAsympValue' type='xs:decimal'/>
        <xs:element name='ForwardExtremeSlip' type='xs:decimal'/>
        <xs:element name='ForwardExtremeValue' type='xs:decimal'/>
        <xs:element name='SideAsympSlip' type='xs:decimal'/>
        <xs:element name='SideAsympValue' type='xs:decimal'/>
        <xs:element name='SideExtremeSlip' type='xs:decimal'/>
        <xs:element name='SideExtremeValue' type='xs:decimal'/>
        <xs:element name='IsDriveWheel' type='xs:boolean'/>
        <xs:element name='Port1' type='xs:integer'/>
        <xs:element name='Port2' type='xs:integer'/>
        <xs:element name='InputGear' type='xs:double'/>
        <xs:element name='OutputGear' type='xs:double'/>
        <xs:element name='LowerLimit' type='xs:float'/>
        <xs:element name='UpperLimit' type='xs:float'/>
        <xs:element name='SensorPortNumberA' type='xs:integer'/>
        <xs:element name='SensorPortNumberB' type='xs:integer'/>
        <xs:element name='SensorConversionFactor' type='xs:double'/>
        <xs:element name='ElevatorType'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:enumeration value='NOT_MULTI'/>
                    <xs:enumeration value='CASCADING_STAGE_1'/>
                    <xs:enumeration value='CASCADING_STAGE_2'/>
                    <xs:enumeration value='CONTINUOUS_STAGE_1'/>
                    <xs:enumeration value='CONTINUOUS_STAGE_2'/>
                </xs:restriction>
            </xs:simpleType>
        </xs:element>
        <xs:element name='DriveType'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:enumeration value='MOTOR'/>
                    <xs:enumeration value='SERVO'/>
                    <xs:enumeration value='WORM_SCREW'/>
                    <xs:enumeration value='BUMPER_PNEUMATIC'/>
                    <xs:enumeration value='RELAY_PNEUMATIC'/>
                    <xs:enumeration value='DUAL_MOTOR'/>
                    <xs:enumeration value='ELEVATOR'/>
                </xs:restriction>
            </xs:simpleType>
        </xs:element>
        <xs:element name='DriveTrainType'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:enumeration value='TANK'/>
                    <xs:enumeration value='HDRIVE'/>
                    <xs:enumeration value='MECANUM'/>
                    <xs:enumeration value='SWERVE'/>
                    <xs:enumeration value='CUSTOM'/>
                    <xs:enumeration value='NONE'/>
                </xs:restriction>
            </xs:simpleType>
        </xs:element>
        <xs:element name='SignalType'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:enumeration value='CAN'/>
                    <xs:enumeration value='PWM'/>
                </xs:restriction>
            </xs:simpleType>
        </xs:element>
        <xs:element name='WheelType'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:enumeration value='NOT_A_WHEEL'/>
                    <xs:enumeration value='NORMAL'/>
                    <xs:enumeration value='OMNI'/>
                    <xs:enumeration value='MECANUM'/>
                </xs:restriction>
            </xs:simpleType>
        </xs:element>
        <xs:element name='SensorType'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:enumeration value='LIMIT'/>
                    <xs:enumeration value='ENCODER'/>
                    <xs:enumeration value='POTENTIOMETER'/>
                    <xs:enumeration value='LIMIT_HALL'/>
                    <xs:enumeration value='ACCELEROMETER'/>
                    <xs:enumeration value='MAGNETOMETER'/>
                    <xs:enumeration value='GYRO'/>
                    <xs:enumeration value='IMU'/>
                    <xs:enumeration value='BEAM_BREAK'/>
                    <xs:enumeration value='ULTRASONIC'/>
                </xs:restriction>
            </xs:simpleType>
        </xs:element>
        <xs:element name='SensorSignalTypeA'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:enumeration value='DIO'/>
                    <xs:enumeration value='ANALOG'/>
                    <xs:enumeration value='SPI'/>
                    <xs:enumeration value='I2C'/>
                    <xs:enumeration value='RS232'/>
                    <xs:enumeration value='UART'/>
                    <xs:enumeration value='USB'/>
                    <xs:enumeration value='ETHERNET'/>
                </xs:restriction>
            </xs:simpleType>
        </xs:element>
        <xs:element name='SensorSignalTypeB'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:enumeration value='DIO'/>
                    <xs:enumeration value='ANALOG'/>
                    <xs:enumeration value='SPI'/>
                    <xs:enumeration value='I2C'/>
                    <xs:enumeration value='RS232'/>
                    <xs:enumeration value='UART'/>
                    <xs:enumeration value='USB'/>
                    <xs:enumeration value='ETHERNET'/>
                </xs:restriction>
            </xs:simpleType>
        </xs:element>
        <!-- definition of attributes -->
        <xs:attribute name='GUID' type='xs:string'/>
        <xs:attribute name='VectorID' type='xs:string'/>
        <xs:attribute name='DriverMetaID' type='xs:integer'/>
        <xs:attribute name='Version'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:pattern value='4\.0\.\d+'/>
                </xs:restriction>
            </xs:simpleType>
        </xs:attribute>
        <!-- definition of complex elements -->
        
        <xs:element name='BXDVector3'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='X'/>
                    <xs:element ref='Y'/>
                    <xs:element ref='Z'/>
                </xs:sequence>
                <xs:attribute ref='VectorID' use='required'/>
            </xs:complexType>
        </xs:element>
        <xs:element name='BallJoint'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='BXDVector3'/>
                </xs:sequence>
            </xs:complexType>
        </xs:element>
        <xs:element name='CylindricalJoint'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='BXDVector3' minOccurs='2' maxOccurs='2'/>
                    <xs:element ref='AngularLowLimit' minOccurs='0' maxOccurs='1'/>
                    <xs:element ref='AngularHighLimit' minOccurs='0' maxOccurs='1'/>
                    <xs:element ref='LinearStartLimit' minOccurs='0' maxOccurs='1'/>
                    <xs:element ref='LinearEndLimit' minOccurs='0' maxOccurs='1'/>
                    <xs:element ref='CurrentLinearPosition'/>
                    <xs:element ref='CurrentAngularPosition'/>
                </xs:sequence>
            </xs:complexType>
        </xs:element>
        <xs:element name='LinearJoint'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='BXDVector3' minOccurs='2' maxOccurs='2'/>
                    <xs:element ref='LinearLowLimit' minOccurs='0' maxOccurs='1'/>
                    <xs:element ref='LinearUpperLimit' minOccurs='0' maxOccurs='1'/>
                    <xs:element ref='CurrentLinearPosition'/>
                </xs:sequence>
            </xs:complexType>
        </xs:element>
        <xs:element name='PlanarJoint'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='BXDVector3' minOccurs='2' maxOccurs='2'/>
                </xs:sequence>
            </xs:complexType>
        </xs:element>
        <xs:element name='RotationalJoint'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='BXDVector3' minOccurs='2' maxOccurs='2'/>
                    <xs:element ref='AngularLowLimit' minOccurs='0' maxOccurs='1'/>
                    <xs:element ref='AngularHighLimit' minOccurs='0' maxOccurs='1'/>
                    <xs:element ref='CurrentAngularPosition'/>
                </xs:sequence>
            </xs:complexType>
        </xs:element>
        <xs:element name='ElevatorDriverMeta'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='ElevatorType'/>
                </xs:sequence>
                <xs:attribute ref='DriverMetaID' use='required'/>
            </xs:complexType>
        </xs:element>
        <xs:element name='PneumaticDriverMeta'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='WidthMM'/>
                    <xs:element ref='PressurePSI'/>
                </xs:sequence>
                <xs:attribute ref='DriverMetaID' use='required'/>
            </xs:complexType>
        </xs:element>
        <xs:element name='WheelDriverMeta'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='WheelType'/>
                    <xs:element ref='WheelRadius'/>
                    <xs:element ref='WheelWidth'/>
                    <xs:element ref='BXDVector3'/>
                    <xs:element ref='ForwardAsympSlip'/>
                    <xs:element ref='ForwardAsympValue'/>
                    <xs:element ref='ForwardExtremeSlip'/>
                    <xs:element ref='ForwardExtremeValue'/>
                    <xs:element ref='SideAsympSlip'/>
                    <xs:element ref='SideAsympValue'/>
                    <xs:element ref='SideExtremeSlip'/>
                    <xs:element ref='SideExtremeValue'/>
                    <xs:element ref='IsDriveWheel'/>
                </xs:sequence>
                <xs:attribute ref='DriverMetaID' use='required'/>
            </xs:complexType>
        </xs:element>
        <xs:element name='JointDriver'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='DriveType'/>
                    <xs:element ref='Port1'/>
                    <xs:element ref='Port2'/>
                    <xs:element ref='InputGear'/>
                    <xs:element ref='OutputGear'/>
                    <xs:element ref='LowerLimit'/>
                    <xs:element ref='UpperLimit'/>
                    <xs:element ref='SignalType'/>
                    <xs:choice maxOccurs='unbounded' minOccurs='0'>
                        <xs:element ref='ElevatorDriverMeta'/>
                        <xs:element ref='PneumaticDriverMeta'/>
                        <xs:element ref='WheelDriverMeta'/>
                    </xs:choice>
                </xs:sequence>
            </xs:complexType>
        </xs:element>
        <xs:element name='RobotSensor'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='SensorType'/>
                    <xs:element ref='SensorPortNumberA'/>
                    <xs:element ref='SensorSignalTypeA'/>
                    <xs:element ref='SensorPortNumberB'/>
                    <xs:element ref='SensorSignalTypeB'/>
                    <xs:element ref='SensorConversionFactor'/>
                </xs:sequence>
            </xs:complexType>
        </xs:element>
        <xs:element name='Node'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='ParentID'/>
                    <xs:element ref='ModelFileName'/>
                    <xs:element ref='ModelID'/>
                    <xs:choice maxOccurs='1' minOccurs='0'>
                        <xs:element ref='BallJoint'/>
                        <xs:element ref='CylindricalJoint'/>
                        <xs:element ref='LinearJoint'/>
                        <xs:element ref='PlanarJoint'/>
                        <xs:element ref='RotationalJoint'/>
                    </xs:choice>
                    <xs:element ref='JointDriver' minOccurs='0' maxOccurs='1'/>
                    <xs:element ref='RobotSensor' minOccurs='0' maxOccurs='unbounded'/>
                </xs:sequence> 
                <xs:attribute ref='GUID' use='required'/>
            </xs:complexType>
        </xs:element>
        <xs:element name='BXDJ'>
            <xs:complexType>
                <xs:sequence>
                    <xs:element ref='Node' minOccurs='0' maxOccurs='unbounded'/>
                    <xs:element ref='DriveTrainType' minOccurs='1' maxOccurs='1'/>
                </xs:sequence>
                <xs:attribute ref='Version' use='required'/>
            </xs:complexType>
        </xs:element>
        
        </xs:schema>
```

The changes in 4.0 were adding a drive train type, renaming the ports to have correct conventions, and adding a better robot sensor format.

The change in 3.0 was adding gear ratios.


Here's an example of what the new BXDJ file itself looks like:

```
<?xml version="1.0" encoding="utf-8"?>
<BXDJ Version="4.0.0">
  <Node GUID="c3bb1b94-dad8-4a8c-aa67-9c09eb9379c1">
    <ParentID>-1</ParentID>
    <ModelFileName>node_0.bxda</ModelFileName>
    <ModelID>Drive Train Assembly1:1-_-elevator 1.0:1-_-wing assmebly 1:1</ModelID>
  </Node>
  <Node GUID="656328ff-7fa7-4d66-8006-8113ca60b0bb">
    <ParentID>0</ParentID>
    <ModelFileName>node_1.bxda</ModelFileName>
    <ModelID>second stage:1</ModelID>
    <LinearJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>16.4087</X>
        <Y>131.5182</Y>
        <Z>-20.1825</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>0.0000</X>
        <Y>1.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <LinearLowLimit>-97.7468</LinearLowLimit>
      <LinearUpperLimit>-1.4046</LinearUpperLimit>
      <CurrentLinearPosition>-97.7468</CurrentLinearPosition>
    </LinearJoint>
    <JointDriver>
      <DriveType>ELEVATOR</DriveType>
      <Port1>3</Port1>
      <Port2>2</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <ElevatorDriverMeta DriverMetaID="2">
        <ElevatorType>NOT_MULTI</ElevatorType>
      </ElevatorDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="ef3222d3-82ae-4cf5-b9cd-ebea2dd85bdb">
    <ParentID>1</ParentID>
    <ModelFileName>node_2.bxda</ModelFileName>
    <ModelID>carriage assemblie:1</ModelID>
    <LinearJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>14.1862</X>
        <Y>132.9228</Y>
        <Z>-20.1825</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>0.0000</X>
        <Y>1.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <LinearLowLimit>-61.5620</LinearLowLimit>
      <LinearUpperLimit>-7.9096</LinearUpperLimit>
      <CurrentLinearPosition>-61.5620</CurrentLinearPosition>
    </LinearJoint>
    <JointDriver>
      <DriveType>ELEVATOR</DriveType>
      <Port1>3</Port1>
      <Port2>2</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <ElevatorDriverMeta DriverMetaID="2">
        <ElevatorType>NOT_MULTI</ElevatorType>
      </ElevatorDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="d032df3b-ef7f-478f-bdf9-2c1dff60e754">
    <ParentID>2</ParentID>
    <ModelFileName>node_3.bxda</ModelFileName>
    <ModelID>arm joint:1</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>10.0587</X>
        <Y>62.9788</Y>
        <Z>-10.0035</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <AngularLowLimit>-1.8151</AngularLowLimit>
      <AngularHighLimit>1.5783</AngularHighLimit>
      <CurrentAngularPosition>1.5783</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <Port1>5</Port1>
      <Port2>2</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
    </JointDriver>
  </Node>
  <Node GUID="a3e31798-f9d2-4d8e-96f9-f600173f6363">
    <ParentID>0</ParentID>
    <ModelFileName>node_4.bxda</ModelFileName>
    <ModelID>5 inch colsons stand in:1</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>33.6121</X>
        <Y>-1.8954</Y>
        <Z>-0.0213</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>0.0000</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <Port1>2</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>6.3402</WheelRadius>
        <WheelWidth>1.5875</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>29.7627</X>
          <Y>-1.8954</Y>
          <Z>-0.0213</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>true</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="0cd376aa-0515-4efd-a432-2c9c102abb0f">
    <ParentID>0</ParentID>
    <ModelFileName>node_5.bxda</ModelFileName>
    <ModelID>5 inch colsons stand in:4</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>33.6121</X>
        <Y>-1.8954</Y>
        <Z>-31.1871</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>0.0000</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <Port1>2</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>6.3404</WheelRadius>
        <WheelWidth>1.5875</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>32.0246</X>
          <Y>-1.8954</Y>
          <Z>-31.1871</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>true</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="260a14b0-a95c-4ce7-b870-f07f7e382c02">
    <ParentID>0</ParentID>
    <ModelFileName>node_6.bxda</ModelFileName>
    <ModelID>5 inch colsons stand in:5</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-30.0225</X>
        <Y>-1.8954</Y>
        <Z>-0.0213</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>0.0000</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <Port1>1</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>6.3404</WheelRadius>
        <WheelWidth>1.5875</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-33.8719</X>
          <Y>-1.8954</Y>
          <Z>-0.0213</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>true</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="97e18eac-319f-46e8-9c1f-f6558e6d8877">
    <ParentID>0</ParentID>
    <ModelFileName>node_7.bxda</ModelFileName>
    <ModelID>5 inch colsons stand in:6</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-33.0147</X>
        <Y>-1.8954</Y>
        <Z>-31.1871</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>-1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>0.0000</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <Port1>1</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>6.3404</WheelRadius>
        <WheelWidth>1.5875</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-31.4272</X>
          <Y>-1.8954</Y>
          <Z>-31.1871</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>true</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="1ffc389c-6a2c-4afc-ad96-82aa679b5683">
    <ParentID>0</ParentID>
    <ModelFileName>node_8.bxda</ModelFileName>
    <ModelID>2 omni:1</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-33.0147</X>
        <Y>-1.8954</Y>
        <Z>27.9695</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>-1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>0.0000</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <Port1>1</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>6.2289</WheelRadius>
        <WheelWidth>1.9006</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-31.5883</X>
          <Y>-1.8954</Y>
          <Z>27.9695</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>true</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="734ae3a8-11c1-4098-9859-30f3ecdc03ea">
    <ParentID>0</ParentID>
    <ModelFileName>node_9.bxda</ModelFileName>
    <ModelID>2 omni:2</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>33.6121</X>
        <Y>-1.8954</Y>
        <Z>27.9695</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>1.3078</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <Port1>2</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>6.2332</WheelRadius>
        <WheelWidth>1.8946</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>32.1869</X>
          <Y>-1.8955</Y>
          <Z>27.9696</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>true</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <DriveTrainType>TANK</DriveTrainType>
</BXDJ>
```