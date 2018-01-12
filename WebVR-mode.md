In the [experiment/webvr](https://github.com/Microsoft/HoloJS/tree/experiment/webvr) branch, a minimal set of WebVR APIs are implemented to enable WebVR rendering in ThreeJS.

The experiment/webvr branch requires a specific ANGLE branch:  [holojs/instanced-passthrough-shader](https://github.com/Almost-Done/angle/tree/holojs/instanced-passthrough-shader). After checking out experiment/webvr, go to the angle directory and make sure to checkout holojs/instanced-passthrough-shader as well.

Notes:
* The HolographicCamera is not required with WebVR rendering.
* Gamepad input is not implemented.
* getVRDisplays is exposed on the holographic object for now. It will eventually be moved to the navigator object.
* This has been minimally tested
* No performance measurements have been done