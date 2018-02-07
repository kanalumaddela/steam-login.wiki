# Installation

```
composer require kanalumaddela/steam-login
```
or

Download the [master](https://github.com/kanalumaddela/steam-login/archive/master.zip) and include `SteamLogin.php`

# Initialization

#### Import  
`use kanalumaddela\SteamLogin\SteamLogin;`

#### Instantiate  
`$steamlogin = new SteamLogin();`  
or  
`$steamlogin = new SteamLogin($options, $suppress);` - pass custom options and boolean to hide **some** exceptions

```php
$options = [
    'method' => 'xml',                                                        // method of retrieving user's info: api/xml
    'api_key' => '',                                                          // api key, http://steamcommunity.com/dev/apikey
    'timeout' => 15,                                                          // # of secs to timeout when validating
    'session' => [
        'name' => 'SteamLogin',                                               // session_name() that gets converted to snake case e.g. My Site -> My_Site
        'lifetime' => 0,                                                      // lifetime of the session, 0 means until browser is closed
        'path' => str_replace(basename(__FILE__), '', $_SERVER['PHP_SELF']),  // session cookie path
        'secure' => isset($_SERVER["HTTPS"])                                  // use secure cookie, server must be HTTPS
    ],
];
```

#### Functions/Methods  

| property                       | description                                           |
| :---                           | :---                                                  |
| `SteamLogin::validRequest()`   | static function to check if `$_GET` has all the required parameters <br> can be used to check before outputting `->player`         |
| `$steamlogin->login()`         | redirects the user to steam via `header()`            |
| `$steamlogin->logout()`        | destroys the session and redirect users back          |
| `$steamlogin->loginURL`        | URL of the steam openid for the current request       |
| `$steamlogin->player`          | object containing player's information (if validated) |

#### Example

w sessions enabled

```php
<?php

require_once __DIR__.'/vendor/autoload.php';
use kanalumaddela\SteamLogin\SteamLogin;

$options = [
    'method' => 'xml',
    'api_key' => '',
    'timeout' => 15,
    'session' => [
        'name' => 'SteamLogin', // gets converted to snake case e.g. My Site -> My_Site
        'lifetime' => 0,
        'path' => str_replace(basename(__FILE__), '', $_SERVER['PHP_SELF']),
        'secure' => isset($_SERVER["HTTPS"])
    ],
];

// init instance
$steamlogin = new SteamLogin();

// redirect to steam
if ($_SERVER['QUERY_STRING'] == 'login') {
    $steamlogin->login();
}

// logout
if ($_SERVER['QUERY_STRING'] == 'logout') {
    $steamlogin->logout();
}

// show login or user info
if (!isset($_SESSION['steamid'])) {
    echo '<a href="?login">'.SteamLogin::button('large', true).'</a>';
} else {
    echo '<a href="?logout">Logout</a>';
    echo '<pre>';
    print_r($_SESSION);
    echo '</pre>';
}
```