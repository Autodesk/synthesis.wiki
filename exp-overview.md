## Exporter Overview

The exporters both generate glTF 2.0 files in accordance to the [glTF specification](https://github.com/KhronosGroup/glTF/blob/master/specification/2.0/README.md#properties-reference).
In the past, the Synthesis exporters used a proprietary JSON format to store data about the shape and mechanical properties of a robot. We considered existing standards such as Pixar’s Universal Scene Description (USD) and the XML-based COLLADA format, as well as creating a custom binary format using Google’s Protobuf library. In the end, we settled on using the GL Transmission Format (glTF) due to its simplicity, extensibility, and emerging popularity as a 3D exchange format.

Synthesis-specific metadata about mechanical joints and physics properties are serialized in the exported glTF files using the [“extras” tag](https://github.com/KhronosGroup/glTF/blob/master/specification/2.0/README.md#reference-extras), a feature in the glTF spec for including miscellaneous data. 
In the future, we hope to refine our method of serializing mechanical and physical properties and create official [glTF extensions](https://github.com/KhronosGroup/glTF/tree/master/extensions#about-gltf-extensions) to standardize the transmission of this mechanical and physical information within glTF.

[Google's Protobuf library](https://developers.google.com/protocol-buffers) is used to standardize the JSON serialization of the Synthesis metadata. The proto file defining the standard used for each of the exporters is `gltf_extras.proto`, located in the root exporter directory. After changes have been made, it may be compiled with `compile_gltf_extras.bat` once you have installed the protobuf compiler and added `protoc.exe` to your system path.

### glTF Synthesis Extras Spec
_See gltf_extras.proto in the root exporter directory for more details_

* The root glTF object optionally contains an array called "joints" of proto Joint objects.
* Some of the glTF "node" objects contain an "uuid" object with a persistent unique id, which are referenced by the proto Joint objects to link components together.
* Each glTF "mesh" optionally contains one proto PhysicalProperties object with the combined physical properties of all primitives in the single mesh.

### Example glTF File
_Two cubes parented to each other with a single rotational joint in between._
```
{
  "asset": {
    "generator": "Autodesk.Synthesis.Fusion.Windows",
    "version": "2.0"
  },
  "extras": {
    "joints": [
      {
        "attributes": {},
        "header": {
          "name": "Rev1",
          "uuid": "e48a1898-474c-4456-b8a6-1675a3fb2d8c"
        },
        "isLocked": false,
        "isSuppressed": false,
        "occurrenceOneUUID": "15eea4fc-1212-4a77-a8a9-5d7208ce14c1",
        "occurrenceTwoUUID": "a6f6a324-aa62-4875-a78a-bc9be7593139",
        "origin": {
          "x": 0.03,
          "y": 0.0,
          "z": 0.06
        },
        "revoluteJointMotion": {
          "rotationAxisVector": {
            "x": 0.0,
            "y": 0.0,
            "z": 1.0
          },
          "rotationLimits": {
            "isMaximumValueEnabled": false,
            "isMinimumValueEnabled": false,
            "isRestValueEnabled": false,
            "maximumValue": 0.0,
            "minimumValue": 0.0,
            "restValue": 0.0
          },
          "rotationValue": 0.0
        }
      }
    ]
  },
  "materials": [
    {
      ... (not shown)
  ],
  "meshes": [
    {
      "extras": {
        "physicalProperties": {
          "area": 0.015,
          "centerOfMass": {
            "x": -0.025,
            "y": 0.025,
            "z": 0.025
          },
          "mass": 0.98125,
          "volume": 0.000125
        }
      },
      "name": "Component1",
      "primitives": [
        {
          "attributes": {
            "NORMAL": 0,
            "POSITION": 1
          },
          "indices": 2,
          "material": 0,
          "mode": 4
        }
      ]
    },
    {
      "extras": {
        "physicalProperties": {
          "area": 0.0216,
          "centerOfMass": {
            "x": 0.08,
            "y": 0.03,
            "z": 0.03
          },
          "mass": 1.6955999999999998,
          "volume": 0.000216
        }
      },
      "name": "Component2",
      "primitives": [
        {
          "attributes": {
            "NORMAL": 3,
            "POSITION": 4
          },
          "indices": 5,
          "material": 1,
          "mode": 4
        }
      ]
    }
  ],
  "nodes": [
    {
      "extras": {
        "uuid": "15eea4fc-1212-4a77-a8a9-5d7208ce14c1"
      },
      "matrix": [
        ... not shown
      ],
      "mesh": 1,
      "name": "Component2:1"
    },
    {
      "children": [
        0
      ],
      "extras": {
        "uuid": "a6f6a324-aa62-4875-a78a-bc9be7593139"
      },
      "matrix": [
        ... not shown
      ],
      "mesh": 0,
      "name": "Component1:1"
    },
    {
      "children": [
        1
      ],
      "name": "CubeDemo v3",
      "rotation": [
        -0.7071067811865477,
        4.403002170714595e-16,
        -3.795691526478105e-17,
        0.7071067811865474
      ],
      "scale": [
        0.01,
        0.01,
        0.01
      ]
    }
  ],
  "scene": 0,
  "scenes": [
    {
      "nodes": [
        2
      ]
    }
  ],
  "accessors": [
    ... (not shown)
  ],
  "bufferViews": [
    ... (not shown)
  ],
  "buffers": [
    {
      "byteLength": 1224
    }
  ]
}
```
