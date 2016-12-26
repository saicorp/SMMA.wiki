First of all we need WebSocket client library, for this example we will use `websocket-client`. Let's install it:
```bash
pip3 install websocket-client
```

## Get API key example
```python
def get_api_key(access_key):
    from websocket import create_connection
    
    ws = create_connection("wss://workbyip.ru:12136/")

    # Our request: one API key with default service
    request = {
        "key": access_key,
        "operation": "add",
        "count": 1,
        "service": 0
    }

    import json
    # Send it
    ws.send(json.dumps(request))

    # Get response
    response = json.loads(ws.recv())

    # Return first element
    return response[0]

## If you want to test it
## just replace access_key by your
## and run python3 smma.py
if __name__ == "__main__":
    access_key = "ethSo8UbieMieMisAa1guu3zaefohng8"
    print(get_api_key(access_key))
```

