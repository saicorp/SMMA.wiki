Let's get generate some API keys!
```
        // Assume it is valid
        let key = 'ethSo8UbieMieMisAa1guu3zaefohng8';
        let request = {
            key,
            operation: 'add',
            count: 3,
            service: 0
        }

        // Don't forget to set correct port
        let uri = "wss://workbyip.ru:12136/";

        ws = new WebSocket(uri);
        ws.onopen = event => {
            ws.send(JSON.stringify(request));
        };
        ws.onmessage = event => {
            let response = JSON.parse(event.data);
            response.forEach(key => {
                console.log(key);
            })
        };
```