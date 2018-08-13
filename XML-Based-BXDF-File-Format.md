In the past, the BXDF file format has been binary. While binary files are great for being efficient with large amounts of data, they are cumbersome when it comes to file formats that contain tree-like data structures and will be often revised and updated with new features. XML-based file formats have a couple notable advantages over binary files.

First, it is very difficult to make binary files backwards-compatible. Even if the smallest of changes are made to the format of a binary file, the data alignment in that file will be thrown off and the file reading has to be reprogrammed. As a result, any old file readers will not work with the updated format and vice versa. The user will have to re-export everything if they want it to work with the updated simulator, and it will be easy to confuse old copies of the file with new ones because the differences between the two aren't inherently obvious. This problem ceases to exist with an XML-based format. It's easy to handle a situation in which a wanted attribute doesn't exist, etc. The old files just wouldn't have the newest features.

Second, XML-based file formats are great for hierarchical representations, which are important to the field exporter (the BXDF file essentially maps out the Inventor Component hierarchy).

## BXDF File Format Specification

Here's the XSD for the current BXDF file format (v.2.2):

```
<xs:schema xmlns:xs='http://www.w3.org/2001/XMLSchema'>

<!-- definition of simple elements -->

<xs:element name='X' type='xs:decimal'/>
<xs:element name='Y' type='xs:decimal'/>
<xs:element name='Z' type='xs:decimal'/>
<xs:element name='W' type='xs:decimal'/>
<xs:element name='Mass' type='xs:decimal'/>
<xs:element name='SubMeshID' type='xs:integer'/>
<xs:element name='CollisionMeshID' type='xs:integer'/>
<xs:element name='PropertySetID' type='xs:string'/>
<xs:element name='Scale' type='xs:decimal'/>
<xs:element name='Convex' type='xs:boolean'/>

<xs:element name='Friction'>
    <xs:simpleType>
        <xs:restriction base='xs:decimal'>
            <xs:minInclusive value='0'/>
            <xs:maxInclusive value='100'/>
        </xs:restriction>
    </xs:simpleType>
</xs:element>

<!-- definition of attributes -->

<xs:attribute name='GUID' type='xs:string'/>
<xs:attribute name='ID' type='xs:string'/>

<xs:attribute name='Version'>
    <xs:simpleType>
        <xs:restriction base='xs:string'>
            <xs:pattern value='2\.2\.\d+'/>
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
        <xs:attribute ref='ID' use='required'/>
    </xs:complexType>
</xs:element>

<xs:element name='BXDQuaternion'>
    <xs:complexType>
        <xs:sequence>
            <xs:element ref='X'/>
            <xs:element ref='Y'/>
            <xs:element ref='Z'/>
            <xs:element ref='W'/>
        </xs:sequence>
        <xs:attribute ref='ID' use='required'/>
    </xs:complexType>
</xs:element>

<xs:element name='NodeGroup'>
    <xs:complexType>
        <xs:sequence>
            <xs:choice minOccurs='0' maxOccurs='unbounded'>
            <xs:element ref='NodeGroup'/>
            <xs:element ref='Node'/>
            </xs:choice>
        </xs:sequence>
        <xs:attribute ref='ID' use='required'/>
    </xs:complexType>
</xs:element>

<xs:element name='BoxCollider'>
    <xs:complexType>
        <xs:sequence>
            <xs:element ref='BXDVector3'/>
        </xs:sequence>
    </xs:complexType>
</xs:element>

<xs:element name='SphereCollider'>
    <xs:complexType>
        <xs:sequence>
            <xs:element ref='Scale'/>
        </xs:sequence>
    </xs:complexType>
</xs:element>

<xs:element name='MeshCollider'>
    <xs:complexType>
        <xs:sequence>
            <xs:element ref='Convex'/>
        </xs:sequence>
    </xs:complexType>
</xs:element>

<xs:element name='PropertySet'>
    <xs:complexType>
        <xs:sequence>
            <xs:choice minOccurs='0' maxOccurs='1'>
                <xs:element ref='BoxCollider'/>
                <xs:element ref='SphereCollider'/>
                <xs:element ref='MeshCollider'/>
            </xs:choice>
            <xs:element ref='Friction'/>
            <xs:element ref='Mass'/>
        </xs:sequence>
        <xs:attribute ref='ID' use='required'/>
    </xs:complexType>
</xs:element>

<xs:element name='Node'>
    <xs:complexType>
        <xs:sequence>
            <xs:element ref='BXDVector3'/>
            <xs:element ref='BXDQuaternion'/>
            <xs:element ref='SubMeshID'/>
            <xs:element ref='CollisionMeshID' minOccurs='0' maxOccurs='1'/>
            <xs:element ref='PropertySetID' minOccurs='0' maxOccurs='1'/>
        </xs:sequence>
        <xs:attribute ref='ID' use='required'/>
    </xs:complexType>
</xs:element>

<xs:element name='BXDF'>
    <xs:complexType>
        <xs:sequence>
            <xs:element ref='PropertySet' minOccurs='0' maxOccurs='unbounded'/>
            <xs:element ref='NodeGroup'/>
        </xs:sequence>
        <xs:attribute ref='Version' use='required'/>
        <xs:attribute ref='GUID' use='required'/>
    </xs:complexType>
</xs:element>

</xs:schema>
```

Here's an example of what the new BXDF file itself looks like:

```
<?xml version="1.0" encoding="utf-8"?>
<BXDF Version="2.2.0" GUID="618f6da1-b120-4a54-83fb-edc2ab002302">
  <PropertySet ID="Ground">
    <BoxCollider>
      <BXDVector3 ID="Scale">
        <X>1.0000</X>
        <Y>1.0000</Y>
        <Z>1.0000</Z>
      </BXDVector3>
    </BoxCollider>
    <Friction>50</Friction>
    <Mass>0.0000</Mass>
  </PropertySet>
  <PropertySet ID="4x4s">
    <BoxCollider>
      <BXDVector3 ID="Scale">
        <X>1.0000</X>
        <Y>1.0000</Y>
        <Z>1.0000</Z>
      </BXDVector3>
    </BoxCollider>
    <Friction>40</Friction>
    <Mass>0.0000</Mass>
  </PropertySet>
  <PropertySet ID="Footballs">
    <MeshCollider>
      <Convex>false</Convex>
    </MeshCollider>
    <Friction>65</Friction>
    <Mass>0.5000</Mass>
  </PropertySet>
  <NodeGroup ID="BunnyBots 2015 Field (Synthesis).iam">
    <NodeGroup ID="BunnyBots 2015 Field:1">
      <Node ID="Ground:1">
        <BXDVector3 ID="Position">
          <X>-411.3346</X>
          <Y>0.0000</Y>
          <Z>822.8452</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.0000</Y>
          <Z>0.0000</Z>
          <W>1.0000</W>
        </BXDQuaternion>
        <SubMeshID>0</SubMeshID>
        <PropertySetID>Ground</PropertySetID>
      </Node>
      <Node ID="BlueLine:1">
        <BXDVector3 ID="Position">
          <X>-498.8488</X>
          <Y>0.0000</Y>
          <Z>21.7995</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>1</SubMeshID>
      </Node>
      <Node ID="RedLine:1">
        <BXDVector3 ID="Position">
          <X>-780.4578</X>
          <Y>0.0000</Y>
          <Z>-2626.9340</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>2</SubMeshID>
      </Node>
      <Node ID="WhiteLine:1">
        <BXDVector3 ID="Position">
          <X>-157.7718</X>
          <Y>0.0000</Y>
          <Z>-321.2723</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>3</SubMeshID>
      </Node>
      <Node ID="Short 4x4:1">
        <BXDVector3 ID="Position">
          <X>-901.8937</X>
          <Y>0.0000</Y>
          <Z>630.5231</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>4</SubMeshID>
        <PropertySetID>4x4s</PropertySetID>
      </Node>
      <Node ID="Short 4x4:2">
        <BXDVector3 ID="Position">
          <X>-901.8937</X>
          <Y>0.0000</Y>
          <Z>-1025.5570</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>4</SubMeshID>
        <PropertySetID>4x4s</PropertySetID>
      </Node>
      <Node ID="Long 4x4:1">
        <BXDVector3 ID="Position">
          <X>1351.5150</X>
          <Y>0.0000</Y>
          <Z>1844.6180</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>5</SubMeshID>
        <PropertySetID>4x4s</PropertySetID>
      </Node>
      <Node ID="Long 4x4:2">
        <BXDVector3 ID="Position">
          <X>518.3948</X>
          <Y>0.0000</Y>
          <Z>1844.6180</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>5</SubMeshID>
        <PropertySetID>4x4s</PropertySetID>
      </Node>
      <Node ID="Ball:1">
        <BXDVector3 ID="Position">
          <X>-238.9398</X>
          <Y>5.7150</Y>
          <Z>711.6547</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>6</SubMeshID>
        <CollisionMeshID>0</CollisionMeshID>
        <PropertySetID>Footballs</PropertySetID>
      </Node>
      <Node ID="Ball:2">
        <BXDVector3 ID="Position">
          <X>-79.0356</X>
          <Y>5.7150</Y>
          <Z>725.8606</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>6</SubMeshID>
        <CollisionMeshID>0</CollisionMeshID>
        <PropertySetID>Footballs</PropertySetID>
      </Node>
      <Node ID="Ball:3">
        <BXDVector3 ID="Position">
          <X>92.3793</X>
          <Y>5.7150</Y>
          <Z>710.4801</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>6</SubMeshID>
        <CollisionMeshID>0</CollisionMeshID>
        <PropertySetID>Footballs</PropertySetID>
      </Node>
      <Node ID="Ball:4">
        <BXDVector3 ID="Position">
          <X>254.7346</X>
          <Y>5.7150</Y>
          <Z>741.1191</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>6</SubMeshID>
        <CollisionMeshID>0</CollisionMeshID>
        <PropertySetID>Footballs</PropertySetID>
      </Node>
      <Node ID="Ball:5">
        <BXDVector3 ID="Position">
          <X>-235.8726</X>
          <Y>5.7150</Y>
          <Z>-728.6904</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>6</SubMeshID>
        <CollisionMeshID>0</CollisionMeshID>
        <PropertySetID>Footballs</PropertySetID>
      </Node>
      <Node ID="Ball:6">
        <BXDVector3 ID="Position">
          <X>-74.9688</X>
          <Y>5.7150</Y>
          <Z>-719.8146</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>6</SubMeshID>
        <CollisionMeshID>0</CollisionMeshID>
        <PropertySetID>Footballs</PropertySetID>
      </Node>
      <Node ID="Ball:7">
        <BXDVector3 ID="Position">
          <X>94.1599</X>
          <Y>5.7150</Y>
          <Z>-754.0339</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>6</SubMeshID>
        <CollisionMeshID>0</CollisionMeshID>
        <PropertySetID>Footballs</PropertySetID>
      </Node>
      <Node ID="Ball:8">
        <BXDVector3 ID="Position">
          <X>260.5839</X>
          <Y>5.7150</Y>
          <Z>-731.5797</Z>
        </BXDVector3>
        <BXDQuaternion ID="Rotation">
          <X>0.0000</X>
          <Y>0.7071</Y>
          <Z>0.7071</Z>
          <W>0.0000</W>
        </BXDQuaternion>
        <SubMeshID>6</SubMeshID>
        <CollisionMeshID>0</CollisionMeshID>
        <PropertySetID>Footballs</PropertySetID>
      </Node>
    </NodeGroup>
  </NodeGroup>
</BXDF>
```