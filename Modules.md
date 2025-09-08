GoTools functionality is distributed across the following GoTools modules.
* **[[gotools-core|Module GoTools Core]]**. A few key modules are used by almost all the others; these have been grouped together in GoTools Core.
  * **[[geometry|Module Geometry]]**: Classes and functionality for representing, storing and manipulating parameterized geometrical objects.
  * **[[creators|Module Creators]]**: Functionality for generating curves and surfaces by approximation, blending, etc.
  * **[[tesselator|Module Tesselator]]**: Functionality for making tesselations of geometry entities.
  * **[[utils|Module Utils]]**: General, low-level functionality.
* **[[compositemodel|Module CompositeModel]]**. Representation, as one unit, of a surface set, including topological entities and operations on a set of surfaces.
* **[[implicitization|Module Implicitization]]**. Approximation of spline curves and surfaces by implicitly defined algebraic entities.
* **[[igeslib|Module IGESlib]]**. Read from and write to the Initial Graphics Exchange Specification (IGES) format.
* **[[intersections|Module Intersections]]**. An object oriented library for finding intersections of geometric objects like spline curves and surfaces. The library handles singular surfaces and singular and near singular intersections.
* **[[isogeometric_model|Module IsogeometricModel]]**. Tools related to isogeometric analysis. Spline surfaces and volumes.
* **[[lrsplines2D|Module LRSplines2D]]**. Classes and tools for locally refineable spline (LR-spline) surfaces.
* **[[lrsplines3D|Module LRSplines3D]]**. Classes and tools for locally refineable spline (LR-spline) volumes.
* **[[parametrization|Module Parametrization]]**. Compute reasonable parametrizations for discrete geometrical objects.
* **[[qualitymodule|Module QualityModule]]**. A set of tools to check the quality of CAD models.
* **[[topology|Module Topology]]**. Adjacency analysis for surface sets.
* **[[trivariate|Module Trivariate]]**. Spline volumes and elementary volumes, including some creation methods.
* **[[trivariatemodel|Module TrivariateModel]]**. A volume model including topology and some operations on the model.
* **[[viewlib|Module ViewLib]]**. Contains the application `goview`, which is a utility to support visualization of curves, surfaces, point clouds and line clouds. The application `goview_vol_and_lr` visualizes LR-spline surfaces and parametric volumes, the latter by showing
their boundary surfaces.

In addition GoTools depends on the following libraries, which are included for convenience:
* [**SISL**](http://www.sintef.no/projectweb/geometry-toolkits/sisl/): SINTEF's spline library, available with GPL license.
* [**TTL**](http://www.sintef.no/Projectweb/Geometry-Toolkits/TTL): SINTEF's generic triangulation library, available with GPL license.
* [**newmat**](http://www.robertnz.net/): Robert Davies' library for matrix operations, available with a permissive license.
