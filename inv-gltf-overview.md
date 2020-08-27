## SynthesisInventorGltfExporter Technical Overview / Devlog
Read these first:
* [Exporter Goals](exp-goals)
* [Exporter Overview](exp-overview)

New to the inventor api? Read [Getting Started with Inventor glTF Exporter Development](inv-gltf-getting-started)

### Devlog
* There seems to be a bug (maybe?) causing Inventor to not listen to nuget binding redirects, meaning we are limited to libraries without version conflicts. This is why we are using outdated and very specific versions of SharpGLTF and protobuf. :(
* SharpGLTF (at least the version we're using) does not provide a method to write extras to a glTF file. In order to get our extras into the glTF file we first fill the glTF data, then serialize it to JSON, then parse it with the Newtonsoft JSON lib, then add the extras, and finally write it out to a file. :(
* There doesn't seem to be a reliable way to get joint origins from the Inventor api, our current solution returns the wrong joint origin some of the time for joints attached to any geometry besides a circle or a point. For example, if the geometry is a line, we assume the joint is attached to the midpoint of the line, but this is wrong if the joint is attached to an endpoint. :((
* There is currently no method in the fusion api to get the view cube orientation. As a workaround, we're moving the viewport camera to view the front and top of the model, then using the camera positions to calculate the model orientation. Luckily the disable animation flag seems to work in Inventor (see fusion overview) so this process is instant. This might break if changes are made to the camera animations.
* There don't seem to be good documentation about using the api for appearances. See the code and spreadsheet in the unused folder for help with using the appearance api.