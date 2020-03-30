## Milestones

Unofficial and **PRIVATE** milestones.

### Milestone #CORE

_Any Tinkerbots model from their user guide can be created using the NRP robot designer._
_Expected to the 4th of February._

- [x] Simple layout _based on CSS grid and flex, directly inspired from mecabricks.com_
    - [x] View3D
    - [x] Part browser
        - [x] Filter
    - [x] Part viewer
- [x] Drag and drop mechanism to add robot parts
    - [x] Slot Anchors display
    - [x] Snap
    - [x] Ghost
- [x] Model-View-Controller design
- [x] Interactions
    - [x] Undo/Redo - Commands stack
    - [x] Selection
    - [x] Delete
    - [x] Move => Handle
    - [x] Rotate => Gizmo
    - [x] Basic move constraints
    - [x] Save (show the model)
- [x] Import Tinkerbots assets
- [x] X3D importer - Minimal X3D support
    - [x] Shape
    - [x] IndexedFaceSet & creaseAngle
    - [x] Sphere
    - [x] Appearance - Material - Texture
    - [x] PBRAppearance - Textures
    - [x] Transform

### Milestone #WEBOTS_EXPORTER

- [x] Webots exporter

### Milestone #WEBOTS_JS

- [x] Replace X3Dom by THREEjs + x3d.js
- [x] X3D importer - Complete X3D support
    - [x] Other Geometric Primitives: Box, ...
    - [x] Lights
    - [x] Fog
    - [x] Background (including textures)
- [ ] SSAO 
- [ ] ~~Stencil Shadows~~ Textured Shadows
- [x] Bloom

### Milestone #USABILITY

Now that all the functionality is working, improve the interface to make it more user-friendly (for example adding shortcuts, copy/paste, showing assets names, etc.).

### Milestone #CONSTRAINTS

To go further, better slots parameters to define constraints should be added/designed.

1. Avoid to add a robot part in an obstructed area

    _THREEjs AABBs or a JS collision library could be used to reject robot part insertions in obstructed areas, before to be added to the model._

2. Slots Parameters and Constraints

    _Some work has been done on the slots parameters, but it's currently only on the robot designer part. It would be good to back port this to Webots._

3. Multiple slots

    _On an axle, one can add at much slots as wanted. This is currently not supported in Webots or NRP robot designer._

4. Revertible slots

    _The Webots Slots are currently defined as a tree having a root slot type and a set of transformed and typed open slots. This is sometimes not sufficient enough to guarantee the building of some model. Typically, for the CubieMaleCube, its root slot type could be "male OR female lego cross slot"._

### Milestone #MROBOT

### Milestone #NRP_INTEGRATION

- [ ] Gazebo exporter
- [x] Build pass
    - [ ] JS shrink => https://javascriptobfuscator.com ?
- [x] CSS for NRP based on NRP requirements (cf. mockup)
- [x] Simplify in prevision of the integration with the NRP toolbar
- [ ] Simple Gazebo models of the assets

## Other features / ideas

To be planned...

- [ ] Deploy to robotbenchmark (?)
    - [ ] Update CSS
- [ ] If possible, automatize the assets importation (slots, etc.)
- [ ] Other assets MBot, etc.
- [ ] Part search