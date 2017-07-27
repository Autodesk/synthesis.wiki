#### The Layout
- [.....] File Header
- [Int32] Number of visual sub-meshes
- [.....] Sub-meshes
- [Int32] Number of collision sub-meshes (Robots only)
- [.....] Sub-meshes
- [.....] Physical Properties

#### The Header
- [UInt8] Revision portion byte.  (Typically indicates backwards compatible changes)
- [UInt8] Revision version byte.  (Backwards compatible changes with few API changes)
- [UInt8] Minor version byte. (Typically indicates beta releases)
- [UInt8] Major version byte. (Typically indicates stable releases)

#### Sub-mesh Format
- [UInt8] Mesh flags.  (Least significant bit is set if the sub-mesh has normals)
- [Int32] Mesh vertex component count (3 * vertex count)
- [.....] Vertex Positions
   * [Flt64] X Position
   * [Flt64] Y Position
   * [Flt64] Z Position
- [Int32] Normal component count (Only if the sub-mesh has normals)
- [.....] Vertex Normals (Only if the sub-mesh has normals)
   * [Flt64] X Normal
   * [Flt64] Y Normal
   * [Flt64] Z Normal
- [Int32] Surface count
- [.....] Surfaces

##### Surface Format
- [.....] Material Information
   + [UInt8] Color Defined (zero if undefined, not zero if defined)
   + [.....] Diffuse Color (Only if defined)
      - [UInt8] Red component [0-255]
      - [UInt8] Green component [0-255]
      - [UInt8] Blue component [0-255]
      - [UInt8] Alpha component [0-255]
   + [Flt32] Transparency [0-1]
   + [Flt32] Translucency [0-1]
   + [Flt32] Specular intensity [0-1]
- [Int32] Number of indices for surface
- [.....] Indices (Zero based, refers to the vertices of this sub-mesh)
   + [Int32] Vertex #1
   + [Int32] Vertex #2
   + [Int32] Vertex #3

#### Physical Properties (Robot meshes only)
- [Flt32] Total mass
- [Flt32] Center of Mass X
- [Flt32] Center of Mass Y
- [Flt32] Center of Mass Z