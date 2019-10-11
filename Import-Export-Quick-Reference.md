_Bold text indicates difference from default settings._
## Blender 2.80 PSK Import Settings
* All
* Reorient bones - > False
* Reorient directly -> False
* Split UV data -> False
* Don't invert root bone -> True
* **Scale down -> False**
* Bone length ratio -> 0.40
* Alt. bone length. -> 5.00
## Blender 2.80 FBX Export Settings
* Main
    * Selected Objects -> Preference, if True make sure you select exactly what you want in Object Mode
    * Active Collection -> Preference, if True make sure everything you want to export is in the active collection
    * **Scale -> 0.01**
    * Apply Scalings -> All Local
    * Forward -> -Z Forward
    * Up -> Y Up
    * All checked
    * !EXPERIMENTAL! Apply Transform -> False
    * Custom Properties -> False
    * Path Method -> Auto
    * Batch Mode -> Off
* Geometry
    * Apply Modifiers -> True
    * Use Modifiers Render Setting -> True
    * **Smoothing -> Face**
    * Loose Edges -> False
    * **Tangent Space -> True**
* Armatures
    * Only Deform Bones -> False
    * **Add Lead Bones -> False **
    * Primary Bone Axis -> Y Axis
    * Secondary Bone Axis -> X Axis
    * Armature FBX Node Type -> Null
* Animation
    * Baked Animation -> True
    * Key All Bones -> True
    * NLA Strips -> True
    * All Actions -> True
    * Force Start/End Keying -> True
    * Sampling Rate -> 1.00
    * Simplify -> 1.00
## Blender 2.79b PSK Import Settings
* All
* Reorient bones - > False
* Reorient directly -> False
* Split UV data -> False
* **Don't invert root bone -> True**
* Bone length ratio -> 0.60
* Alt. bone length. -> 5.00
## Blender 2.79b FBX Export Settings
* Version -> FBX 7.4 binary
* Main
    * Selected Objects -> Preference, if True make sure you select exactly what you want in Object Mode
    * **Scale -> 0.01**
    * Apply Scalings -> All Local
    * Forward -> -Z Forward
    * Up -> Y Up
    * All checked
    * !EXPERIMENTAL! Apply Transform -> False
    * Custom Properties -> False
    * Path Method -> Auto
    * Batch Mode -> Off
* Geometry
    * Apply Modifiers -> True
    * Use Modifiers Render Setting -> True
    * **Smoothing -> Face**
    * Loose Edges -> False
    * **Tangent Space -> True**
* Armatures
    * Only Deform Bones -> False
    * **Add Lead Bones -> False **
    * Primary Bone Axis -> Y Axis
    * Secondary Bone Axis -> X Axis
    * Armature FBX Node Type -> Null
* Animation
    * Baked Animation -> True
    * Key All Bones -> True
    * NLA Strips -> True
    * All Actions -> True
    * Force Start/End Keying -> True
    * Sampling Rate -> 1.00
    * Simplify -> 1.00
## 3DS Max PSK Import Settings (All Default)
* Mesh Import
    * See-Thru Mesh -> False
    * Load skeleton only -> False
* Animation Import
    * Update animation length -> True
    * Fix loop animation -> False
    * Play animation -> False
    * Import at slider position - False
    * Translation mode -> Use from AnimSet
* Materials
    * Path to materials -> False (Optional, can be set up later)
    * Look in subfolders -> True
    * On missing texture -> do nothing
* Mesh Settings
    * Bone size -> 0.5
    * Mesh scale -> 1.0
    * Reposition existing bones -> True
    * Mesh rotation -> Yaw: 0, Pitch: 0, Roll: 0 
    * Mesh offset -> X: 0.0, Y: 0.0, Z: 0.0
* Advanced Settings
    * Reorient bones -> False
    * Don't conjugate root bone -> False
## 3DS Max FBX Export Settings (All Default)
* Include
    * Geometry
        * Smoothing Groups
        * Split per-vertex Normals
        * Tangents and Binormals
        * TurboSmooth
        * Preserve Instances
        * Selection Sets
        * Convert Deforming Dummies to Bones
        * Triangulate
        * Preserve edge orientation
    * Animation
        * Animation
    * Cameras
        * Cameras
    * Lights
        * Lights
    * Embed Media
        * Embed Media
* Advanced Options
    * Units
        * Automatic
    * Axis Conversion
        * Up Axis
    * UI
        * Show Warning Manager
        * Generate Log Data
    * FBX File Format
        * Type
        * Version
* Information
    * Seriously, all default, this is a lot to type out for no change.
## Unreal Engine Editor FBX Import Settings (Literally 1 Change)
* Mesh
    * Skeletal Mesh
    * Import Mesh
    * Skeleton
    * Update Skeleton Reference
    * Use T0As Ref Pose
    * Import Meshes in Bone Hierarchy
    * Import Morph Targets
    * Keep Overlapping Vertices
    * Import Mesh LODs
    * **Normal Import Method -> Normals and Tangents**
    * Normal Generation Method
    * Create Physics Asset
    * Physics Asset
* Animation
    * That's a lot of settings.
* Transform
    * Import Translation
    * Import Rotation
    * Import Uniform Scale
* Miscellaneous
    * Convert Scene
    * Force Front XAxis
    * Convert Scene Unit
    * Override Full Name
* Material
    * Search Location
    * Base Material Name
    * Import Materials
    * Import Textures