# AR Interior Design System

A smartphone augmented-reality (AR) application that lets users place and interact with virtual furniture in a real room.
The iPhone is the primary platform (ARKit, with LiDAR Scene Reconstruction on supported models); Android (ARCore) is still supported.

## Team members and roles

| Member | Student ID | Role |
|---|---|---|
| Abror Jo'raboyev | 230363 | AR / Unity development: AR session, camera, plane (surface) detection, Unity project setup |
| Mirjalol Abdujalilov | 220564 | 3D models and UI: furniture models and prefabs, furniture selection panel, control buttons |
| Samandar Mirxosilov | 230146 | Interaction, testing and documentation: place / move / rotate / resize / delete, Android testing, report and README |

## Problem and use case

**Problem.** When people furnish or redesign a room they have to guess: will this sofa fit, does the color match, is there enough space to walk around it? Measuring and imagining the result is slow and error-prone, and a wrong purchase is expensive.

**Use case.** The user points the phone at the room, chooses a piece of furniture from a catalog, and sees it in real size, in their own room, in real time. They can then move, rotate, resize or delete it until it fits, and take a photo of the result.

**Who benefits.** Home owners and renters planning a room, and furniture shops that want customers to preview products before buying.

## What's new in v1.5

- **iPhone first.** ARKit through AR Foundation; iOS 16 or later.
- **LiDAR Scene Reconstruction.** On iPhones with LiDAR the app builds a 3D mesh of the room in the background. LiDAR support is detected at runtime; iPhones without LiDAR and Android phones fall back to plane detection.
- **Continuous scanning.** Scanning starts with the app and keeps running while you use menus, the catalog or the editing tools. There is no Start/Finish step.
- **No visible grid.** Planes and the LiDAR mesh are used internally for placement but never drawn over the camera.
- **Minimal interface inspired by the iOS Measure app.** A thin centre circle shows where furniture will go, and controls are compact.
- **Photo button.** Saves the AR scene (camera image + placed furniture, without buttons) to the Photos library.
- **Diagnostics panel.** Grouped status for AR tracking, LiDAR, mesh and occlusion; the full technical log sits behind *Details*.
- Furniture can now be scaled down to 30 % (was 50 %).

## Technology

- **Unity 6** (6000.6.5f1) with the Universal Render Pipeline (URP) - 3D engine and build pipeline
- **C#** - application scripts
- **AR Foundation 6.6** - Unity's cross-platform AR framework (planes, raycasts, anchors, meshing, occlusion)
- **Apple ARKit XR Plugin 6.6** - tracking, plane detection, LiDAR scene reconstruction and depth on iPhone
- **Google ARCore XR Plugin 6.6** - tracking and plane detection on Android
- **Input System, uGUI, TextMeshPro, Unity Test Framework**
- A small native iOS plugin (Objective-C++, Photos framework) for saving photos

Data flow: phone camera and sensors (+ LiDAR) -> ARKit / ARCore -> AR Foundation (planes, mesh, depth) -> Unity scene and C# scripts -> furniture prefabs and UI.

## How to build and run

### Requirements (iPhone, primary)

- macOS with **Unity 6000.6.5f1** (via Unity Hub) and the **iOS Build Support** module.
- **Xcode** (26 or later) and an Apple ID added in Xcode for signing.
- An **iPhone with iOS 16 or later**. LiDAR (iPhone 12 Pro or newer Pro models) is optional: without it the app uses plane detection.

### Requirements (Android, optional)

- Unity 6000.6.5f1 with **Android Build Support** (OpenJDK, Android SDK & NDK).
- An **ARCore-supported Android phone** (Android 8.0 / API 26 or higher) with USB debugging and Google Play Services for AR.

> AR does not work in the Unity editor's Play mode: it needs a real camera and sensors. Use the *DemoScene* (a virtual room) to try the furniture tools in the editor.

### Build steps

1. Open the `ARInteriorDesign` folder in Unity Hub with Unity 6000.6.5f1.
2. Run **AR Interior → 1. Import TextMeshPro Essentials**, then **AR Interior → 2. Run Full Setup**. The setup wizard generates the scenes, furniture prefabs, UI and platform settings.
3. Run **AR Interior → 3. Validate Project** and check that no problems are reported.
4. iPhone: **AR Interior → 5. Build iOS Xcode project**. Then open `Builds/iOS/Xcode/Unity-iPhone.xcodeproj` in Xcode, choose your Team under *Signing & Capabilities*, connect the iPhone and press **Run**.
   Android: **AR Interior → 4. Build Android APK**, then install `Builds/Android/ARInteriorDesign.apk`.

On macOS the whole iOS pipeline (setup, validation, EditMode + PlayMode tests, Xcode project) can also be run from Terminal with `Builds/ci/run_full_ios.command` while Unity is closed.

### Using the app

1. Start the app and allow camera access. Scanning starts automatically.
2. Move the phone slowly around the room. The status at the top shows *LiDAR · Scanning* (or *Scanning* without LiDAR).
3. Tap **+** and choose a piece of furniture. It appears at the centre circle when the circle is on the floor or a table; otherwise tap a surface to place it.
4. Tap a piece of furniture to select it, then use **Move**, **Rotate**, **Scale** or **Delete**. Tap the active tool again to leave it.
5. Tap the **shutter** button to save a photo of the room with the furniture to Photos.
6. Tap **i** for diagnostics. Swipe down on the catalog's handle (or tap *Done*) to close the catalog.

## Current features

- Automatic AR session and continuous room scanning
- LiDAR Scene Reconstruction with runtime device check and fallback to plane detection
- Horizontal and vertical plane detection; placement on floors and tables (planes or the hidden LiDAR mesh)
- Ten procedurally modelled furniture pieces with real-world sizes: Modern Chair, Dining Table, Sofa, Floor Lamp, Bookshelf, Armchair, Coffee Table, Double Bed, Wardrobe, Potted Plant
- Select (yellow-orange outline), move (floor drag or X/Y/Z handles), rotate (optional 15° snap), scale (30 % up to a per-model maximum), delete
- World anchors for stable placement; handling of tracking loss and app pause
- Real-world occlusion with depth (LiDAR depth or people segmentation on iPhone)
- Photo capture of the AR scene to the Photos library
- Diagnostics panel; editor Demo scene; automated EditMode and PlayMode tests

## Known limitations

- Detection needs reasonable lighting and surfaces with visible texture.
- The LiDAR mesh is used for placement only (no mesh-based occlusion, physics, export or saving of the scan).
- Long continuous LiDAR scanning increases battery use and device temperature.
- Photos are saved at screen resolution.
- Layouts are not saved between sessions; there is no collision between furniture pieces.
- The newest version (v1.5.1) still needs a full manual test on an iPhone; see `Documentation/IPHONE_TEST_CHECKLIST.md`.

## Possible future work

- Larger catalog, color and material options
- Save and load room layouts
- Use the LiDAR mesh for occlusion and "does it fit" warnings
- Room measuring
- Meta Quest support

## Project structure

```
Assets/
  ARInterior/
    Scripts/Runtime/   AR (LiDAR scanner, planes, session status), Interaction, Furniture, Capture (photo), UI, Core
    Scripts/Editor/    Setup wizard, scene/UI builders, validator, procedural furniture modelling
    Scenes/            MainARScene (AR) and DemoScene (virtual room)
    Prefabs/           Furniture and AR prefabs
    Art/               Generated models, materials, textures, UI sprites, app icon
    Shaders/           Outline, AR background with occlusion margin
    Tests/             EditMode and PlayMode tests
  Plugins/iOS/         Native photo-saving plugin
Packages/              Unity package manifest (AR Foundation, ARKit, ARCore)
ProjectSettings/
Documentation/         Architecture, user guide, test report, device checklists, known limitations
Builds/ci/             Command-line build and test scripts (macOS)
```

## License and credits

Developed as a university course project. The furniture models, textures, UI icons and app icon are generated by the project's own scripts. The font (Liberation Sans, via TextMeshPro) is licensed under the SIL Open Font License. Unity packages are used under the Unity Companion License.
