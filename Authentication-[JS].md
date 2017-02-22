First, look at our [test client](https://178.33.39.189:9001/), here we review how it works.

```javascript
// Ask user to take camera control
navigator.mediaDevices.getUserMedia({
    video: true
}).then(function (stream) {
    // The simplest way to record video is to use WebRTC
    var recordRTC = RecordRTC(stream, {
        mimeType: 'video/webm; codecs=vp9', // Choose codec
        bitsPerSecond: 750000, // Set bitrate
        type: 'video',
        frameInterval: 1,
        video: { // 640x480 is enough in most cases
            width: 640,
            height: 480
        }
    });

    recordRTC.initRecorder();

    // We set it to 2500 milliseconds, but resulting video
    // will contain about 25-30 frames
    var duration = 2500;

    // Set duration and recording stopped callbalck
    recordRTC.setRecordingDuration(duration).onRecordingStopped(function (url) {
        // Fist of all, we should stop getting video from camera
        stream.getVideoTracks()[0].stop();

        // API key
        var api_key = "smma-XofDWJ6fnGsg12NMVo23HcpL";
        // URI
        var wsUri = "wss://workbyip.ru:21145/" + api_key;
        // Open new WebSocket, it will automatically connect
        websocket = new WebSocket(wsUri);

        // Set on open handler
        websocket.onopen = function (evt) {
            // Check size of recorded data
            if (recordRTC.getBlob().size > 1024 * 1024) {
                websocket.close();
            }
            // Send video
            websocket.send(recordRTC.getBlob());
        };

        // Set close handler
        websocket.onclose = function (evt) {
            // Check Close Code
            if (evt.code == 1000) {
                // All okay
            } else if (evt.code == 1008) {
                // SMMA disallowed auth 
            } else {
                // Another error happened
            }
        };
    });

    // Now, then all is set up correctly, we can start the recording
    recordRTC.startRecording();
});
```

Download and put [RecordRTC.min.js](https://178.33.39.189:9001/RecordRTC.min.js) to your static folder and add this line to your page:
```html
<script src="RecordRTC.min.js"></script>
```
Simplest way to download it from our server:
```bash
wget https://178.33.39.189:9001/RecordRTC.min.js --no-check-certificate
```

Feel free to do whatever you want: record video any time you want, etc.
