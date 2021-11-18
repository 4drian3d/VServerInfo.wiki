### `info_format`

In the main format of the plugin you can use placeholders:

#### `<onlineservers>`

It will display a list of online servers with the format and hover you set in "`server_available_format`" and "`hover_available_format`" respectively.

#### `<offlineservers>`

It will display the names of the servers that are offline. You can configure the format in which they will be displayed from "`server_not_available_format`".

### `hover_available_format` and `server_available_format`

#### `<server>`

It will tell you the name of the server

#### `<motd>`

It will show you the motd of the respective server.

#### `<count>`

It will show you the number of users connected to this server.

#### `<maxcount>`

It will show you the maximum number of users that can connect to this server.

#### `<ip>`

It will tell you the server ip

### `server_not_available_format`

#### `<server>`

It will tell you the name of the server

#### `<count>`

It will show you the number of users connected to this server.

In some cases, the ping to the server may fail, therefore, you are provided with this data that will show the connected players according to the information Velocity has. 
Although the vast majority of the time it will return a value of 0 because the server is actually down.

#### `<ip>`

It will tell you the server ip