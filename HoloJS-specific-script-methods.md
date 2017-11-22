### Detect when running in HoloJS

HoloJS custom script methods are encapsulated in the global "holographic" object. To detect when running in HoloJS, check for hte presence of the "holographic" object:

`isHoloJs = (typeof holographic !== 'undefined');`

### Rendering mode
HoloJS supports 3 rendering modes. The current rendering mode is set in holographic.renderMode. The possible values are:
1. 0 = flat; this mode is enabled when HoloJS runs on non-holographic devices (desktop)
2. 1 = auto stereo; enabled when HoloJS runs on the HoloLens and auto-stereo is enabled (default).
3. 2 = instanced stereo; enabled when HoloJS runs on the HoloLens and the script is responsible for stereo rendering through instancing.