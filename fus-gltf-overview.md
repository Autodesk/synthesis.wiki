## SynthesisFusionGltfExporter Technical Overview / Devlog
Read these first:
* [Exporter Goals](exp-goals)
* [Exporter Overview](exp-overview)

New to the fusion api? Read [Getting Started with Fusion Exporter Development](fus-gltf-getting-started)

### Devlog
* There is a bug in the fusion api causing api methods to return incorrect appearances for assemblies with STEP imported components. We were unable to find a workaround, hopefully it gets fixed in a future version of fusion.
* The python dependency installation method is likely to break in a future Fusion 360 update. Currently, the exporter installs pip if necessary and then uses pip to install all of the needed python libraries. If an official api for getting pip deps is added, the exporter should be changed to use it asap.
* When a fusion add-in is run on startup, any ui api call generates exceptions. To work around this, we're waiting for a DocumentActivated event to actually run the setup methods.
* We're using the glTF datastructures and the .gltf save method of the pygltflib library, however, we're not using their save method for .glb as it is slow and has bugs.
* There is currently no method in the fusion api to get the view cube orientation. As a workaround, we're moving the viewport camera to view the front and top of the model, then using the camera positions to calculate the model orientation. There is a bug causing camera movements to view cube positions to animate even if the animation flag is off. This hacky workaround involves running adsk.doEvents() ~50 times to wait for the camera animation to finish playing. This is very likely to break if changes are made to the fusion camera animations. (pls add view cube api) :((
* There don't seem to be good documentation about using the api for appearances. See the code and spreadsheet in the unused folder for help with using the appearance api.