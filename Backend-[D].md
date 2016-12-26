If you are using vibe.d your server-side SMMA code will be pretty simple:
```d
import vibe.data.json;
import vibe.http.websockets;
import vibe.vibe;

// Simple function to get new API key from SMMA server
static string get_api_key(const string access_key)
{
  auto ws_url = URL("wss://workbyip.ru:12136/");
  auto ws = connectWebSocket(ws_url);

  // One API key with default service
  auto request = Json([
      "key":Json(access_key),
      "operation": Json("add"),
      "count": Json(1),
      "service": Json(0)
      ]);

  // Serialize and send our request 
  ws.send(request.serializeToJsonString());

  // Block
  ws.waitForData();

  // Data is here, jsut parse it
  Json response = ws.receiveText.parseJsonString();

  // Getting first element as a string
  return response[0].get!string;
}

int main()
{
    // Let's try!
    string api_key = get_api_key("ethSo8UbieMieMisAa1guu3zaefohng8");
    // And print it
    logInfo(api_key);

    return 0;
}
```