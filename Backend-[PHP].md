Here we will show how to get new API key.

## WebSockets
First of all, we need WebSocket library, for example [phpws](https://github.com/Devristo/phpws) (notice you should have php-mbstring extension).
If you already use composer, you know what to to do. If not, you should create `composer.json` file in your project directory:
```json
{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/Devristo/phpws"
        }
    ],
    "require": {
        "devristo/phpws": "dev-master"
    }
}
```
Now, install composer by `sudo apt install composer`, run `composer install` (or `composer require devristo/phpws dev-master` if you already have used composer) and it will install all dependencies.

## Code
```php
<?php
// Composer autoloader
require_once("vendor/autoload.php");

// You can init logger anywhere
$logger = new \Zend\Log\Logger();
$writer = new Zend\Log\Writer\Stream("php://output");
$logger->addWriter($writer);

// synchronous function to get one API key
function get_api_key(string $access_key, Zend\Log\LoggerInterface $logger) {
    $loop = \React\EventLoop\Factory::create();

    $client = new \Devristo\Phpws\Client\WebSocket("wss://workbyip.ru:12136/", $loop, $logger);

    // This is our request: add one API key with default service
    $request = array('key' => $access_key, 'operation' => 'add', 'count' => 1, 'service' => 0);

    // Once connected, we should send our request
    $client->on("connect", function() use ($request, $client) {
        $client->send(json_encode($request));
    });

    $api_key = null;
    // And then the answer come, parse it and get first element of JSON array
    $client->on("message", function($message) use (&$api_key, $client) {
        $msg = json_decode($message->getData());
        $api_key = $msg[0];
        // That's all what we want, close connection
        $client->close();
    });

    $client->open();
    // Block until connection not closed
    $loop->run();

    return $api_key;
}

// get and print API key
echo get_api_key("ethSo8UbieMieMisAa1guu3zaefohng8", $logger);
?>
```
## Test it
```bash
php -f smma.php
```

## What about services?
```php
<?php
abstract class SMMAService
{
    const STORE = 0x01;
    const HASH = 0x02;
    const FACE_DETECTION = 0x04;
    const MASK_DETECTION = 0x08;
    const FACE_IDENTIFICATION = 0x10;
}

// Use bitwise operator OR to combine services
$desired_service = SMMAService::STORE | SMMAService::FACE_DETECTION;
?>
```