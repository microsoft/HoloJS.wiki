## For an introduction to spatial anchors and shared experiences, please read these articles:

* [Coordinate systems](https://developer.microsoft.com/en-us/windows/mixed-reality/coordinate_systems)
* [Spatial anchors](https://developer.microsoft.com/en-us/windows/mixed-reality/spatial_anchors)

## JavaScript anchor methods
HoloJS provides access to spatial anchors and the spatial anchor store. Scripts can create, delete, enumerate, export and import spatial anchors.


### Create new anchors


```javascript
new SpatialAnchor(translation);
new SpatialAnchor(translation, rotation);
```

* **translation**

    Anchor position (3D translation), relative to scene origin. Object of type {x : 0, y : 1, z : 2};

* **rotation**

    Anchor rotation quaternion relative to scene origin. Object of type {x : 0, y : 0, z : 0, w : 1};

### Enumerate saved anchors:
```javascript
holographic.anchors.enumerateAnchors(function);
```

* **function**

    A function to be execute when enumeration completes. Receives and array of anchors as parameter

### Open saved anchor
```javascript
holographic.anchors.openAnchor(name, function);
```
* **name**

    The name (ID) of the anchor to open. The ID can be obtained from enumerating anchors or is the ID used to save the anchor previously.
* **function**

    A function to be execute on open complete. Receives a parameter to indicate success/failure and the opened anchor.

### Delete saved anchor
```javascript
holographic.anchors.deleteAnchor(name, function);
```
* **name**

    The name (ID) of the anchor to delete. The ID can be obtained from enumerating anchors or is the ID used to save the anchor previously.
* **function**

    A function to be execute on delete complete.

### Save anchor
```javascript
holographic.anchors.saveAnchor(anchor, name, function);
```
* **anchor**

    The anchor to save. It can be an anchor that was opened previously or a new SpatialAnchor
* **name**

    The name (ID) of the anchor.
* **function**

    A function to be execute on save complete.

### Export anchor
```javascript
holographic.anchors.exportAnchor(anchor, name, function);
```
* **anchor**

    The anchor to export. It can be an anchor that was previously saved to the store of or a new SpatialAnchor
* **name**

    The name (ID) to give the anchor in the exported stream.
* **function**

    A function to be execute on export complete. The function receives a buffer which represents the exported anchor.


### Import anchors
```javascript
holographic.anchors.exportAnchor(buffer, function);
```
* **buffer**

    The binary buffer to import anchors from. The buffer must be from a previously exported anchor.
* **function**

    A function to be execute on import complete. The function receives an array of anchors and their corresponding names (ID). The names are those assigned during export