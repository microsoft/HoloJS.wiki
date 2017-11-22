## HoloJS detection
To detect when running in HoloJS, check for the presence of the global "holographic" object:  
`isHoloJs = (typeof holographic !== 'undefined');`

When HoloJS is detected, rendering to the screen is done through a canvas:  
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
Spatial input is available through the standard [add/remove]EventListener:  
`canvas.addEventListener("spatial_input_type", onSpatialSourcePress);`  
Spatial input type can be one of the following:
`sourcepress, sourcerelease, sourcelost, sourcedetected, sourceupdate `