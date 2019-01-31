Unofficial milestones.

## Milestone 1 - basic core functionality

_Expected to the 4th of February._

- [x] Simple layout _based on CSS grid and flex, directly inspired from mecabricks.com_
    - [x] View3D
    - [x] Part browser
        - [x] Filter
    - [ ] Part viewer
- [x] Drag and drop mechanism to add robot parts
    - [x] Slot Anchors display
    - [x] Snap
    - [x] Ghost
- [x] Model-View-Controller design
- [ ] Interactions
    - [x] Undo/Redo - Commands stack
    - [x] Selection
    - [x] Delete
    - [ ] Move => Handle
    - [ ] Rotate => Gizmo
    - [ ] Grid-snap
    - [x] Save (show the model)
- [x] Import Tinkerbots assets
- [x] X3D importer - Minimal X3D support
    - [x] Shape
    - [x] IndexedFaceSet & creaseAngle
    - [x] Sphere
    - [x] Appearance - Material - Texture
    - [x] PBRAppearance - Textures
    - [x] Transform

## Milestone #WEBOTS_EXPORTER

- [ ] Webots exporter
- [ ] Deploy to robotbenchmark (?)

## Milestone #NRP_INTEGRATION

- [ ] Gazebo exporter
- [ ] Build pass
    - [ ] JS shrink => https://javascriptobfuscator.com ?
- [ ] CSS for NRP based on NRP requirements (cf. mockup)
- [ ] Simplify in prevision of the integration with the NRP toolbar
- [ ] Simple Gazebo models of the assets

## Milestone #WEBOTS_JS

- [ ] Replace X3Dom by THREEjs + x3d.js
- [ ] ~~Stencil Shadows~~ Textured Shadows
- [ ] SSAO 
- [ ] Bloom
- [ ] X3D importer - Complete X3D support
    - [ ] Other Geometric Primitives: Box, ...
    - [ ] Lights
    - [ ] Fog
    - [ ] Background (including textures)


## Other features / ideas to be added as milestones

- [ ] If possible, automatize the assets importation (slots, etc.)
- [ ] Slots Parameters and Constraints
- [ ] Part rejection mechanism (based on THREE.js AABB?)
- [ ] Other assets MBot, etc.
- [ ] Part search