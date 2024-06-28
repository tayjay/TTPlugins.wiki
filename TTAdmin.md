# Introduction
This plugin adds remote management and monitoring capabilities to SCP:SL. For verified servers, Northwood does provide a centralized capability for this as well, but more limited. The idea for this plugin is to allow someone to setup 'remote-remote' admin features.

This plugin is meant for technical users, giving raw API access to the game. If you're looking for something that works out of the box for server management I suggest the plugin CedMod.

### Features:
- Adds a RESTful API to the game, allowing an authorized individual to query and manage the server remotely
- Adds a WebSocket Server to the game, allowing for real-time EXILED event monitoring from afar.

Both of these features are disabled by default. They can be enabled in the TTAdmin area of the EXILED configs. They are disabled to make it an opt-in feature rather than the default to minimize server performance impact and opening security holes.

Before enabling the features also make sure to close inbound traffic to your server on the required ports to all traffic except sources you trust (Default is 8080 and 8081).

## Authorization
All connections to this plugin require an API key in the HTTP header. You need to send the following header alongside all connections to the server, otherwise your connection will be dropped with a 401 response:
```
API-Key: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```
For compatibility with systems that don't support custom Headers in Web Socket connections (I'm looking at you Javascript) the API key can alternatively be included in the connection string, see WebSockets section below.

You API key is currently stored in the EXILED config file for your server. After the plugin has been ran once it will generate a new random key under the entry: `t_t_admin -> api_key`. Keep this secret at all times, only entering into systems you trust. This key gives full, unfettered access to your server.

The key location will be changed to a more secure one later. The Config file is accessible by other plugins.

If you believe your key has been compromised, shutdown your server, in the EXILED config delete the entire line starting with `api_key`, and relaunch. A new key will be generated.

## REST API

Adds Endpoints to work with the server remotely. Anything that can send GET and POST requests should allow someone to manage their server. For testing I suggest the tools Postman and Insomnia.

### Connecting
To connect to your server you will want to setup your ports and hostname, but this is the default setup

`GET/POST http://127.0.0.1:8080/ENDPOINT`

### `GET /tps`
Gets the current TPS of the server
- Query: None
- Response:
`{ 'Tps': # }`

### `POST /command`
Execute a command remotely

### `GET /player`
Get information about a specified player
- Query: `?id=#` or `?name=STRING`

### `GET /player/all`
Get information about all players on the server

### `GET /cassiewords`
Return the list of all words that CASSIE is able to say

### `GET /facility`
Get a JSON representation of the facility layout, including all rooms
- Query
- Response
- Note: This is a relatively large query, about 80KB

### `GET /playercount`
Get a count of how many players are connected to the server

### `GET /room`
Get information about a room based on its name, which can be found through the Player or Door data objects
- Query: `?name=STRING`

### `GET /round`
Get information about the current round

### `POST /round`
Interact with the current round

### `POST /lobby`
Interact with the lobby state



## WebSockets

Connect using `ws://127.0.0.1:8081`.

If you cannot use Custom Headers connect with this instead: `ws://127.0.0.1:8081?API-Key=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

For testing, try using Postman.

!!! **Note**: The WebSocket headers on this currently have issues with strict parsing requirements, such as those used by NodeJS `ws` library. Use the appropriate method for your system to disable strict http parsing or you may see errors about invalid characters in the response header.

### Subscribing

To make use of the connection you need to subscribe to 1 or more event streams. You can subscribe to these events by sending a JSON encoded messages after connecting using the following format:
```json
{
   "subscribe": [
      "name_one",
      "name_two",
      "name_x"
   ]
}
```
If you don't mind the noise, and want everything send this instead
```json
{
   "subscribe": [
      "*"
   ]
}
```
If you want to stop listening to one or more events you can send this, note you currently can't unsubscribe from individual events if you subscribe to "*"
```json
{
   "unsubscribe": [
      "name_one",
      "name_two",
      "name_x"
   ]
}
```

### Events
Note: These event messages are broadcast 1 game tick after they occur and cannot be directly modified. All object states returned will be what they are after the event has occured. For example, if someone attempts to change their held item and it is canceled, the PlayerData object will show they still have the old item. To interact or confirm the current state of the game use the appropriate REST API endpoint to do so.

Use these event names in the Subscribe message above to be notified when they occur.

- `round_start`
  - The round has started
- `spawned`
  - A player has spawned/changed roles
- `kicked`
  - A player has been kicked from the game
- `banned`
  - A player has been banned
- `joined`
  - A player has joined the server
- `left`
  - A player has left the server
- `hurt`
  - A player has been hurt
- `died`
  - A player has died
- `changed_item`
  - A player has changed their held item
- `interacting_door`
  - A player has tried to open/close a door
- `interacting_elevator`
  - A player has tried to cycle an elevator
- `waiting_for_players`
  - The server is ready to accept players
- `round_ended`
  - The round has completed
- `round_restarting`
  - The round is restarting, kicking players and regenerating the map
- `generated`
  - The game map has finished generating
- `warhead_starting`
  - The warhead as been activated
- `warhead_stopping`
  - The warhead has been stopped
- `warhead_detonated`
  - The warhead has detonated
- `remote_admin_command_executed`
  - The server has processed and is returning the result of a RemoteAdmin command
- `console_command_executed`
  - Responding to local admin command
- `player_game_console_command_executed`
  - The server is responding to the player's `~` command
- `engaging_generator`
  - A generator has completed its countdown and is now active
- `starting_generator`
  - A player is turning on a generator
- `stopping_generator`
  - A player is turning off a generator

