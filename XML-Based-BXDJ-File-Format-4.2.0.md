# BXDJ 4.2.0 File Format Specification

## Here's the XSD for the BXDJ file format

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
        <xs:element name='HasBrake' type='xs:boolean'/>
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
        <xs:element name='SoftwareExportedWith'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:enumeration value='INVENTOR'/>
                    <xs:enumeration value='FUSION_360'/>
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
        <xs:element name='MotorType'>
            <xs:simpleType>
                <xs:restriction base='xs:string'>
                    <xs:enumeration value='GENERIC'/>
                    <xs:enumeration value='CIM'/>
                    <xs:enumeration value='MINI_CIM'/>
                    <xs:enumeration value='BAG_MOTOR'/>
                    <xs:enumeration value='REDLINE_775_PRO'/>
                    <xs:enumeration value='_9015'/>
                    <xs:enumeration value='BANEBOTS_775_18v'/>
                    <xs:enumeration value='BANEBOTS_775_12v'/>
                    <xs:enumeration value='BANEBOTS_550_12v'/>
                    <xs:enumeration value='ANDYMARK_775_125'/>
                    <xs:enumeration value='SNOW_BLOWER'/>
                    <xs:enumeration value='NIDEN_BLDC'/>
                    <xs:enumeration value='THROTTLE_MOTOR'/>
                    <xs:enumeration value='WINDOW_MOTOR'/>
                    <xs:enumeration value='NEVEREST'/>
                    <xs:enumeration value='TETRIX_MOTOR'/>
                    <xs:enumeration value='MODERN_ROBOTICS_MATRIX_12V'/>
                    <xs:enumeration value='REV_ROBOTICS_HD_HEX_12V'/>
                    <xs:enumeration value='REV_ROBOTICS_CORE_HEX_12V'/>
                    <xs:enumeration value='VEX_V5_Smart_Motor'/>
                    <xs:enumeration value='VEX_269'/>
                    <xs:enumeration value='VEX_393'/>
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
                    <xs:pattern value='4\.2\.\d+'/>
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
                    <xs:element ref='MotorType'/>
                    <xs:element ref='Port1'/>
                    <xs:element ref='Port2'/>
                    <xs:element ref='InputGear'/>
                    <xs:element ref='OutputGear'/>
                    <xs:element ref='LowerLimit'/>
                    <xs:element ref='UpperLimit'/>
                    <xs:element ref='SignalType'/>
                    <xs:element ref='HasBrake'/>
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
                    <xs:element ref='SoftwareExportedWith' minOccurs='1' maxOccurs='1'/>
                </xs:sequence>
                <xs:attribute ref='Version' use='required'/>
            </xs:complexType>
        </xs:element>
</xs:schema>
```

## Here's an example of what the BXDJ file itself looks like:

```
<?xml version="1.0" encoding="utf-8"?>
<BXDJ Version="4.2.0">
  <Node GUID="48d870e5-7ee4-4232-bb9b-76af161204d8">
    <ParentID>-1</ParentID>
    <ModelFileName>node_0.bxda</ModelFileName>
    <ModelID>Drivetrain Assembly:1-_-Electronics:1-_-Superstructure Assembly:1</ModelID>
  </Node>
  <Node GUID="6d8314de-31d4-45b0-be97-4073a34b445f">
    <ParentID>0</ParentID>
    <ModelFileName>node_1.bxda</ModelFileName>
    <ModelID>am-3047_4inDuraOmniV2:1</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-57.1654</X>
        <Y>-19.4349</Y>
        <Z>-31.4358</Z>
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
      <MotorType>GENERIC</MotorType>
      <Port1>1</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <HasBrake>false</HasBrake>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.0116</WheelRadius>
        <WheelWidth>2.5426</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-56.2103</X>
          <Y>-19.4368</Y>
          <Z>-31.4376</Z>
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
  <Node GUID="50dfd448-0030-40f5-bf98-3fbd4f564627">
    <ParentID>0</ParentID>
    <ModelFileName>node_2.bxda</ModelFileName>
    <ModelID>217-8000-001 Wheel Assembly:1</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-57.4822</X>
        <Y>-19.4339</Y>
        <Z>-4.4509</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>-1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>-0.9358</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <MotorType>GENERIC</MotorType>
      <Port1>1</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <HasBrake>false</HasBrake>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.1609</WheelRadius>
        <WheelWidth>2.9542</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-55.4933</X>
          <Y>-19.4329</Y>
          <Z>-4.4533</Z>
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
  <Node GUID="f145ae76-76fa-4df3-bfb3-8d305cb6f473">
    <ParentID>0</ParentID>
    <ModelFileName>node_3.bxda</ModelFileName>
    <ModelID>217-8000-001 Wheel Assembly:2</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-57.1539</X>
        <Y>-19.4343</Y>
        <Z>22.5381</Z>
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
      <MotorType>GENERIC</MotorType>
      <Port1>1</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <HasBrake>false</HasBrake>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.1604</WheelRadius>
        <WheelWidth>2.9549</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>-55.1642</X>
          <Y>-19.4355</Y>
          <Z>22.5404</Z>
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
  <Node GUID="f46e895e-b5bd-4ffc-bf9c-c3f610c30548">
    <ParentID>0</ParentID>
    <ModelFileName>node_4.bxda</ModelFileName>
    <ModelID>am-3047_4inDuraOmniV2:2</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>23.4964</X>
        <Y>-19.4369</Y>
        <Z>-31.4374</Z>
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
      <MotorType>GENERIC</MotorType>
      <Port1>2</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <HasBrake>false</HasBrake>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.0015</WheelRadius>
        <WheelWidth>2.5411</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>20.9553</X>
          <Y>-19.4363</Y>
          <Z>-31.4342</Z>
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
  <Node GUID="5f803e1d-1df1-45bc-bcf0-24ab8e919a39">
    <ParentID>0</ParentID>
    <ModelFileName>node_5.bxda</ModelFileName>
    <ModelID>217-8000-001 Wheel Assembly:3</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>22.9980</X>
        <Y>-19.4350</Y>
        <Z>-4.4668</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>-1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>0.2345</CurrentAngularPosition>
    </RotationalJoint>
    <JointDriver>
      <DriveType>MOTOR</DriveType>
      <MotorType>GENERIC</MotorType>
      <Port1>2</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <HasBrake>false</HasBrake>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.1601</WheelRadius>
        <WheelWidth>2.9524</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>20.8704</X>
          <Y>-19.4375</Y>
          <Z>-4.4662</Z>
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
  <Node GUID="cfaed117-1fd0-48da-9ba9-6e29613281fa">
    <ParentID>0</ParentID>
    <ModelFileName>node_6.bxda</ModelFileName>
    <ModelID>217-8000-001 Wheel Assembly:4</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>23.1367</X>
        <Y>-19.4294</Y>
        <Z>22.5462</Z>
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
      <MotorType>GENERIC</MotorType>
      <Port1>2</Port1>
      <Port2>0</Port2>
      <InputGear>1</InputGear>
      <OutputGear>1</OutputGear>
      <LowerLimit>0.0000</LowerLimit>
      <UpperLimit>0.0000</UpperLimit>
      <SignalType>PWM</SignalType>
      <HasBrake>false</HasBrake>
      <WheelDriverMeta DriverMetaID="0">
        <WheelType>NORMAL</WheelType>
        <WheelRadius>5.1607</WheelRadius>
        <WheelWidth>2.9556</WheelWidth>
        <BXDVector3 VectorID="WheelCenter">
          <X>21.1463</X>
          <Y>-19.4304</Y>
          <Z>22.5437</Z>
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
  <Node GUID="a9d8e6cd-9d85-49d5-b928-1aa232c00316">
    <ParentID>0</ParentID>
    <ModelFileName>node_7.bxda</ModelFileName>
    <ModelID>am-3435+4IN+Stealth+Wheel+375+HEX+Bore:1</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-22.6991</X>
        <Y>18.6651</Y>
        <Z>10.4722</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>-1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>0.0000</CurrentAngularPosition>
    </RotationalJoint>
  </Node>
  <Node GUID="b37825a9-d521-44ed-9a20-92508406c4cb">
    <ParentID>0</ParentID>
    <ModelFileName>node_8.bxda</ModelFileName>
    <ModelID>am-3435+4IN+Stealth+Wheel+375+HEX+Bore:2</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-7.4591</X>
        <Y>18.6651</Y>
        <Z>10.4722</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>-1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>-1.6050</CurrentAngularPosition>
    </RotationalJoint>
  </Node>
  <Node GUID="685c7191-4f3e-4481-9f7d-ddaee6c8bb8a">
    <ParentID>0</ParentID>
    <ModelFileName>node_9.bxda</ModelFileName>
    <ModelID>Gear Claw Two:1</ModelID>
    <RotationalJoint>
      <BXDVector3 VectorID="BasePoint">
        <X>-4.9493</X>
        <Y>15.0278</Y>
        <Z>-27.7726</Z>
      </BXDVector3>
      <BXDVector3 VectorID="Axis">
        <X>1.0000</X>
        <Y>0.0000</Y>
        <Z>0.0000</Z>
      </BXDVector3>
      <CurrentAngularPosition>-1.7112</CurrentAngularPosition>
    </RotationalJoint>
  </Node>
  <DriveTrainType>TANK</DriveTrainType>
  <SoftwareExportedWith>INVENTOR</SoftwareExportedWith>
</BXDJ>
```