Let's write function to get one new key:
```js
"use strict"

var get_api_key = (access_key, callback) => {
    // Our request: one API key with default service
    let request = {
        key: access_key,
        operation: 'add',
        count: 1,
        service: 0
    }

    // Don't forget to set correct port
    let uri = 'wss://workbyip.ru:12136/';

    let ws = new require('ws')(uri);

    ws.onopen = event => {
        ws.send(JSON.stringify(request));
    };

    ws.onmessage = event => {
        let response = JSON.parse(event.data);
            callback(response[0]);
    };
}

// Test it
let access_key = 'ethSo8UbieMieMisAa1guu3zaefohng8';
get_api_key(access_key, api_key => {
    console.log('got c: ' + api_key);
});
```