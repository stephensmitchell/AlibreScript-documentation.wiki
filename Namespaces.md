*Namespace organization of the AlibreScript API*

## AlibreScript.API

**Primary namespace containing all AlibreScript API types and interfaces**

### Assembly & Part Types
- [Assembly](Assembly) — Main assembly operations and management
- [AssembledPart](AssembledPart) — Individual parts within assemblies
- [AssembledSubAssembly](AssembledSubAssembly) — Sub-assembly handling
- [Part](Part) — Core part creation and manipulation
- [Feature](Feature) — Part features and operations

### Sketching & Drawing Types
- [Sketch](Sketch) — 2D sketching operations
- [Sketch3D](Sketch3D) — 3D sketching functionality
- [SketchPoint](SketchPoint) / [SketchPoint3D](SketchPoint3D) — Point handling
- [TwoD](TwoD) / [ThreeD](ThreeD) — Dimension operations

### Geometry Types
- [Line](Line) / [Line3D](Line3D) — Line creation and manipulation
- [Circle](Circle) — Circle operations
- [CircularArc](CircularArc) / [CircularArc3D](CircularArc3D) — Arc handling
- [Ellipse](Ellipse) / [EllipticalArc](EllipticalArc) — Ellipse operations
- [Polyline](Polyline) / [Polyline3D](Polyline3D) — Multi-segment lines
- [Bspline](Bspline) / [Bspline3D](Bspline3D) — B-spline curves

### Core Geometric Elements
- [Point](Point) — Point operations
- [Axis](Axis) — Axis definitions
- [Plane](Plane) — Plane operations
- [Edge](Edge) — Edge handling
- [Face](Face) — Face operations
- [Vertex](Vertex) — Vertex operations

### Configuration & Parameter Types
- [Configuration](Configuration) — Configuration management
- [GlobalParameters](GlobalParameters) — Global parameter handling
- [Parameter](Parameter) — Individual parameters
- [ParameterTypes](ParameterTypes) — Parameter type definitions
- [ParameterUnits](ParameterUnits) — Parameter unit definitions
- [UnitTypes](UnitTypes) — Supported unit types
- [LockTypes](LockTypes) — Configuration lock types

### Utility & System Types
- [Windows](Windows) — Window operations
- [WindowsInputTypes](WindowsInputTypes) — Windows input type definitions
- [CSharp](CSharp) — C# integration utilities
- [GuideCurveTypes](GuideCurveTypes) — Guide curve type definitions

### Interfaces
- [IAxis](IAxis) — Axis interface definition
- [IPlane](IPlane) — Plane interface definition
- [IPoint](IPoint) — Point interface definition

## Nested Namespaces

### AlibreScript.API.Assembly
- [Assembly.ConstraintBoundsType](Assembly.ConstraintBoundsType) — Assembly constraint boundary definitions

### AlibreScript.API.CircularArc
- [CircularArc.ArcType](CircularArc.ArcType) — 2D circular arc type definitions

### AlibreScript.API.CircularArc3D
- [CircularArc3D.ArcType](CircularArc3D.ArcType) — 3D circular arc type definitions

### AlibreScript.API.Part
- [Part.DirectionType](Part.DirectionType) — Direction type definitions
- [Part.EndCondition](Part.EndCondition) — End condition definitions
- [Part.FileTypes](Part.FileTypes) — File type definitions

### AlibreScript.API.Sketch
- [Sketch.Constraints](Sketch.Constraints) — Sketch constraint management

---

## AlibreScript.API.Assembly

- [Assembly.ConstraintBoundsType](Assembly.ConstraintBoundsType) — Assembly constraint bounds types

## AlibreScript.API.CircularArc

- [CircularArc.ArcType](CircularArc.ArcType) — Types of circular arcs

## AlibreScript.API.CircularArc3D

- [CircularArc3D.ArcType](CircularArc3D.ArcType) — Types of circular arcs

## AlibreScript.API.Part

- [Part.DirectionType](Part.DirectionType) — Extrusion directions - extrude along...
- [Part.EndCondition](Part.EndCondition) — Extrusion end conditions - extrude until...
- [Part.FileTypes](Part.FileTypes) — Supported file types

### AlibreScript.API.Sketch
- [Sketch.Constraints](Sketch.Constraints) — Sketch constraint management
