## Exporter Design Goals
_This is our ongoing list of the overarching design goals we want the Synthesis exporters to meet._
* The exporter add-ins should be minimal. Whenever possible, move processing like mesh simplification into the engine.
  * Will make it much easier to add support for other CAD programs.
* Use open standards for serializing data.
  * Allows us to make use of existing libraries for serializing/deserializing.
  * Exporter add-ins can be used for applications besides Synthesis.
* The exporters should not distinguish between vehicles (robots) and static structures (fields); either can have joints or motors. 
* There should be nothing FRC-specific in the exporters.