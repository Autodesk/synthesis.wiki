As the BXDJ format is going to eventually be deprecated and replaced with SDF (Simulation Description Format), the BXDA format needs to be updated to accommodate. SDF doesn't have any integrated mesh format, so a separate binary mesh format is still necessary, but certain properties that were previously a part of a BXDA file (notably physical properties) can be represented within SDF. This allows the file to be much less complex. In addition, all materials are now stored in a separate material library and referenced by zero-based index. Without further ado, I present...

# The New BXDA File Format

### The Layout
- [.....] File Header
- [Int32] Number of Sub-meshes
- [.....] Sub-meshes

#### The Header
- [UInt8] Revision portion byte.  (Typically indicates backwards compatible changes)
- [UInt8] Revision version byte.  (Backwards compatible changes with few API changes)
- [UInt8] Minor version byte. (Typically indicates beta releases)
- [UInt8] Major version byte. (Typically indicates stable releases)

#### Sub-mesh Format
- [UInt8] Flags
  - [Bit 1] 0 if visual, 1 if collision (If collision, no surfaces)
  - [Bit 2] 1 if submesh has normals
- [Int32] Number of vertices
- [.....] Vertices
  - [Flt32] Vertex X
  - [Flt32] Vertex Y
  - [Flt32] Vertex Z
- [Int32] Number of normals
- [.....] Normals
  - [Flt32] Normal X
  - [Flt32] Normal Y
  - [Flt32] Normal Z
- [Int32] Number of surfaces
- [.....] Surfaces

#### Surface Format
- [Int32] Material ID (From materials listed in BXDM file)
- [Int32] Number of triangular faces
- [.....] Triangular faces (in counter-clockwise order)
  - [Int32] Vertex #1
  - [Int32] Normal #1
  - [Int32] Vertex #2
  - [Int32] Normal #2
  - [Int32] Vertex #3
  - [Int32] Normal #3