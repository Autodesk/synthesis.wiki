## Exporter Overview

The exporters both generate glTF 2.0 files in accordance to the [glTF specification](https://github.com/KhronosGroup/glTF/blob/master/specification/2.0/README.md#properties-reference).
In the past, the Synthesis exporters used a proprietary JSON format to store data about the shape and mechanical properties of a robot. We considered existing standards such as Pixar’s Universal Scene Description (USD) and the XML-based COLLADA format, as well as creating a custom binary format using Google’s Protobuf library. In the end, we settled on using the GL Transmission Format (glTF) due to its simplicity, extensibility, and emerging popularity as a 3D exchange format.

Synthesis-specific metadata about mechanical joints and physics properties are serialized in the exported glTF files using the [“extras” tag](https://github.com/KhronosGroup/glTF/blob/master/specification/2.0/README.md#reference-extras), a feature in the glTF spec for including miscellaneous data. 
In the future, we hope to refine our method of serializing mechanical and physical properties and create official [glTF extensions](https://github.com/KhronosGroup/glTF/tree/master/extensions#about-gltf-extensions) to standardize the transmission of this mechanical and physical information within glTF.

[Google's Protobuf library](https://developers.google.com/protocol-buffers) is used to standardize the JSON serialization of the Synthesis metadata. The proto file defining the standard used for each of the exporters is `gltf_extras.proto`, located in the root exporter directory. After changes have been made, it may be compiled with `compile_gltf_extras.bat` once you have installed the protobuf compiler and added `protoc.exe` to your system path.
