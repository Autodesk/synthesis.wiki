In the past, the BXDJ file format has been binary.  While binary files are great for being efficient with large amounts of data, they are cumbersome when it comes to backwards-compatibility and features that rely on a tree-like structure of the file.  For these reasons, the BXDJ file is now XML-based.

## BXDJ File Format Specification

Here's the XSD for the current BXDJ file format (v.2.0.0):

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

Here's an example of what the new BXDJ file itself looks like:

```
<?xml version="1.0" encoding="utf-8"?>
<BXDJ Version="2.0.0">
  <Node GUID="f1225b7a-180e-456b-88d1-7315b0086001">
    <ParentID>-1</ParentID>
    <ModelFileName>node_0.bxda</ModelFileName>
    <ModelID>_weldbead:1-_-chassiselectronicspanelback-_-chassiselectronicspanelfront-_-cimpleboxofficial:1-_-cimpleboxofficial:2-_-frame-_-wheelblock:1-_-wheelblock:2-_-wheelblock:3-_-wheelblock:4-_-wheelblock:5-_-wheelblock:6-_-</ModelID>
  </Node>
  <Node GUID="73e3566d-0605-4508-bdb0-40ea17a0cf76">
    <ParentID>0</ParentID>
    <ModelFileName>node_1.bxda</ModelFileName>
    <ModelID>andymarkwheel:5-_-</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-7.4402</X>
        <Y>-5.2027</Y>
        <Z>-20.2500</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>0.0000</X>
        <Y>0.0000</Y>
        <Z>-1.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>0.9177</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <PortA>1</PortA>
      <PortB>1</PortB>
      <LowerLimit>-100.0000</LowerLimit>
      <UpperLimit>-100.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.0932</WheelRadius>
        <WheelWidth>1.7484</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-7.4366</X>
          <Y>-5.1790</Y>
          <Z>-22.2524</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>false</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="cf41b137-6593-46f4-aea7-90b343bde039">
    <ParentID>0</ParentID>
    <ModelFileName>node_2.bxda</ModelFileName>
    <ModelID>andymarkwheel:4-_-</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-40.1902</X>
        <Y>-5.2027</Y>
        <Z>-20.2500</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>0.0000</X>
        <Y>0.0000</Y>
        <Z>-1.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>1.6492</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <PortA>1</PortA>
      <PortB>1</PortB>
      <LowerLimit>-100.0000</LowerLimit>
      <UpperLimit>-100.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.0932</WheelRadius>
        <WheelWidth>1.7484</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-7.4366</X>
          <Y>-5.1790</Y>
          <Z>-22.2524</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>false</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="6073e269-729f-4317-a214-3326a9a70a89">
    <ParentID>0</ParentID>
    <ModelFileName>node_3.bxda</ModelFileName>
    <ModelID>andymarkwheel:6-_-</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>25.3098</X>
        <Y>-5.2027</Y>
        <Z>-20.2500</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>0.0000</X>
        <Y>0.0000</Y>
        <Z>1.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>-2.2191</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <PortA>1</PortA>
      <PortB>1</PortB>
      <LowerLimit>-100.0000</LowerLimit>
      <UpperLimit>-100.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.0932</WheelRadius>
        <WheelWidth>1.7484</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-7.4366</X>
          <Y>-5.1790</Y>
          <Z>-22.2524</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>false</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="b7b06f7e-a510-4540-9208-5619dfad4c5e">
    <ParentID>0</ParentID>
    <ModelFileName>node_4.bxda</ModelFileName>
    <ModelID>andymarkwheel:1-_-</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-40.1902</X>
        <Y>-5.2027</Y>
        <Z>20.2500</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>0.0000</X>
        <Y>0.0000</Y>
        <Z>-1.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>0.0000</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <PortA>2</PortA>
      <PortB>1</PortB>
      <LowerLimit>-100.0000</LowerLimit>
      <UpperLimit>-100.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.0932</WheelRadius>
        <WheelWidth>1.7485</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-40.1934</X>
          <Y>-5.1789</Y>
          <Z>22.2480</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>false</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="81e1f555-33d4-4a07-b5a8-f159ae6e1ea6">
    <ParentID>0</ParentID>
    <ModelFileName>node_5.bxda</ModelFileName>
    <ModelID>andymarkwheel:2-_-</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-7.4402</X>
        <Y>-5.2027</Y>
        <Z>20.2500</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>0.0000</X>
        <Y>0.0000</Y>
        <Z>-1.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>-1.3760</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <PortA>2</PortA>
      <PortB>1</PortB>
      <LowerLimit>-100.0000</LowerLimit>
      <UpperLimit>-100.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.0932</WheelRadius>
        <WheelWidth>1.7485</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-40.1934</X>
          <Y>-5.1789</Y>
          <Z>22.2480</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>false</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
  <Node GUID="58edb7da-9148-46ac-b9bb-1f7f79bc8bf4">
    <ParentID>0</ParentID>
    <ModelFileName>node_6.bxda</ModelFileName>
    <ModelID>andymarkwheel:3-_-</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>25.3098</X>
        <Y>-5.2027</Y>
        <Z>20.2500</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>0.0000</X>
        <Y>0.0000</Y>
        <Z>1.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>-2.9961</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <PortA>2</PortA>
      <PortB>1</PortB>
      <LowerLimit>-100.0000</LowerLimit>
      <UpperLimit>-100.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.0932</WheelRadius>
        <WheelWidth>1.7485</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-40.1934</X>
          <Y>-5.1789</Y>
          <Z>22.2480</Z>
        </BXDVector3>
        <ForwardAsympSlip>1.5000</ForwardAsympSlip>
        <ForwardAsympValue>5.0000</ForwardAsympValue>
        <ForwardExtremeSlip>1.0000</ForwardExtremeSlip>
        <ForwardExtremeValue>7.0000</ForwardExtremeValue>
        <SideAsympSlip>1.5000</SideAsympSlip>
        <SideAsympValue>5.0000</SideAsympValue>
        <SideExtremeSlip>1.0000</SideExtremeSlip>
        <SideExtremeValue>7.0000</SideExtremeValue>
        <IsDriveWheel>false</IsDriveWheel>
      </WheelDriverMeta>
    </JointDriver>
  </Node>
</BXDJ>
```