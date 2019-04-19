Use the **SpeechRecognizer** to incorporate voice input into HoloJs apps.
Call SpeechRecognizer.isAvailable() to check if a speech recognizer is available for the script.

***
### Methods

* **start()**

Starts recognizing the keywords enabled with setKeywords.
* **stop()**

Stops speech recognition. The list of keywords is retained.

* **setKeywords(keywords)**

Sets which keywords to match during voice recognition. The keywords parameter is an array of strings. Must be called before start to have an effect.
```
var speechRecognizer= new SpeechRecognizer();
speechRecognizer.setKeywords(["start"]);
speechRecognizer.start();
```
***

### Events
* **onresult**

Triggered when a new mesh is added.
```
var speechRecognizer= new SpeechRecognizer();
speechRecognizer.onresult = function(result) {
    if (result.text === "start" && result.confidence > 0.75) {
        console.log("got a match");
    }
};
speechRecognizer.setKeywords(["start"]);
speechRecognizer.start();
```