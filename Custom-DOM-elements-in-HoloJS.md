## HoloJS detection
To detect when running in HoloJS, check for the presence of the global "holographic" object:  
`isHoloJs = (typeof holographic !== 'undefined');`

When HoloJS is detected, rendering to the screen/headset is done through the holographic canvas:  
`let canvas = document.createElement('exp-holo-canvas');`  

A WebGL context can be created on this canvas; everything rendered to the WebGL context will be displayed on the app's window on desktop or as immersive content on the HoloLens.

## Rendering modes
HoloJS supports 3 rendering modes. The rendering mode is set in holographic.renderMode. The possible values are:

### Flat (desktop)
`holographic.renderMode === 0`  
Enabled when HoloJS runs on non-holographic devices (desktop). Use standard view and projection matrices when rendering in this mode. The script is free to move the camera as needed.

### Auto-stereo (HoloLens)
`holographic.renderMode === 1`  
Enabled when HoloJS runs on the HoloLens and auto-stereo is enabled (default).  

When running in auto-stereo mode, the application should retrieve the projection and view matrices using:  
`let params = holographic.getHolographicCameraParameters();`    
`let viewMatrix = params.mid.viewMatrix;`   
`let projectionMatrix = (params.mid.projectionMatrix);`  

The application should render with these matrices to achieve a proper auto-stereo effect on the HoloLens. Camera movement is driven by HoloJS (through the view matrix) to world lock the rendered content.

### Instanced-stereo (HoloLens)
`holographic.renderMode === 2`  
Enabled when HoloJS runs on the HoloLens. The script is responsible for stereo rendering through instancing.

## Input
### Mouse and keyboard
Mouse and keyboard input are available on the canvas element using the standard addEventListener and removeEventListener methods.

### Spatial input
Spatial input is available through the standard addEventListener and removeEventListener:  
`canvas.addEventListener("sourcepress", onSpatialSourcePress);`  
Fires on spatial input source press.  

`canvas.addEventListener("sourcerelease", onSpatialSourcePress);`  
Fires on spatial input source release.  

`canvas.addEventListener("sourcedetected", onSpatialSourcePress);`  
Fires when a spatial input source is detected (e.g. hand is detected).  

`canvas.addEventListener("sourceupdate ", onSpatialSourcePress);`  
Fires when a spatial input source change is detected (e.g. position changed).

The spatial input message contains the following fields:  
`x, y,z`  
The coordinates where input was detected

`isPressed`  
Whether the source of input is in the pressed state or not.

### Spatial mapping
Spatial mapping data can be requested through addEventListener as well:  
`window.addEventListener("spatialmapping", onSurfaceAvailable);`  

Optionally, spatial mapping options can be set prior to the call:  
`window.spatialMappingOptions = { scanExtentMeters: { x: 5, y: 5, z: 3 }, trianglesPerCubicMeter: 100 };`  
The extent controls the volume to scan while trianglesPerCubMeter controls the LOD of the returned mesh. Avoid using too large of a volume or very high LODs as the size of returned data can be very large.

### Speech recognition
Speech recognition is supported for voice commands. To add voice commands and get notifications when they are spoken use this snipped of script:  

`window.voiceCommands = ["start", "stop"];`  
`window.addEventListener("voicecommand", onVoice);`  
`function onVoice(e) { console.log("Voice command: " + e.command + "; confidence: " + e.confidence); }`  

Voice commands don't have to be dictionary words and you can use any number of commands. The list of commands can be changed on the fly; there is no need to remove/re-add the event listener. For performance purposes, remove the event listener when speech recognition is no longer needed.