# aria2p

aria2p package.

Command-line tool and library to interact with an aria2c daemon process with JSON-RPC.

Modules:

- **`api`** –

  Deprecated. Import from [`aria2p`](<https://pawamoy.github.io/aria2p/0.13.0/index.md#aria2p>) directly.
- **`cli`** –

  The CLI submodule.
- **`client`** –

  Deprecated. Import from [`aria2p`](<https://pawamoy.github.io/aria2p/0.13.0/index.md#aria2p>) directly.
- **`debug`** –

  Deprecated. Import from [`aria2p`](<https://pawamoy.github.io/aria2p/0.13.0/index.md#aria2p>) directly.
- **`downloads`** –

  Deprecated. Import from [`aria2p`](<https://pawamoy.github.io/aria2p/0.13.0/index.md#aria2p>) directly.
- **`interface`** –

  Deprecated.
- **`options`** –

  Deprecated. Import from [`aria2p`](<https://pawamoy.github.io/aria2p/0.13.0/index.md#aria2p>) directly.
- **`stats`** –

  Deprecated. Import from [`aria2p`](<https://pawamoy.github.io/aria2p/0.13.0/index.md#aria2p>) directly.
- **`utils`** –

  Deprecated. Import from [`aria2p`](<https://pawamoy.github.io/aria2p/0.13.0/index.md#aria2p>) directly.

Classes:

- **`API`** –

  A class providing high-level methods to interact with a remote aria2c process.
- **`BitTorrent`** –

  Information retrieved from a torrent file.
- **`Client`** –

  The JSON-RPC client class.
- **`ClientException`** –

  An exception specific to JSON-RPC errors.
- **`Download`** –

  Class containing all information about a download, as retrieved with the client.
- **`Engine`** –

  Identity and capabilities of a connected aria2 or aria2-next daemon.
- **`EngineCapabilities`** –

  Features available through the connected engine.
- **`File`** –

  Information about a download's file.
- **`Notification`** –

  A helper class for notifications.
- **`Options`** –

  This class holds information retrieved with the `get_option` or `get_global_option` methods of the client.
- **`Stats`** –

  This class holds information retrieved with the `get_global_stat` method of the client.

Functions:

- **`add`** –

  Add magnet subcommand.
- **`add_magnets`** –

  Add magnet subcommand.
- **`add_metalinks`** –

  Add metalink subcommand.
- **`add_torrents`** –

  Add torrent subcommand.
- **`call`** –

  Call subcommand.
- **`check_args`** –

  Additional checks for command line arguments.
- **`enable_logger`** –

  Enable the logging of messages.
- **`get_method`** –

  Return the actual aria2 method name from a differently formatted name.
- **`get_parser`** –

  Return a parser for the command-line options and arguments.
- **`list_downloads`** –

  Print downloads selected by exact GIDs or case-sensitive shell-style name patterns.
- **`listen`** –

  Listen subcommand.
- **`load_configuration`** –

  Return dict from TOML formatted string or file.
- **`main`** –

  Run the main program.
- **`parse_options_string`** –

  Parse string of options.
- **`pause`** –

  Pause subcommand.
- **`purge`** –

  Purge subcommand.
- **`remove`** –

  Remove subcommand.
- **`resume`** –

  Resume subcommand.
- **`show`** –

  Show subcommand.
- **`top`** –

  Top subcommand.

Attributes:

- **`CallReturnType`** –

  Type for the return value of a JSON-RPC call.
- **`CallsType`** –

  Type for batch\_call method: a list of tuples composed of method name, parameters and ID.
- **`DEFAULT_HOST`** –

  Default host for the remote process.
- **`DEFAULT_ID`** –

  Default ID for JSON-RPC calls. It is used when no ID is provided by the user.
- **`DEFAULT_PATH`** –

  Default JSON-RPC path for the remote process.
- **`DEFAULT_PORT`** –

  Default port for the remote process.
- **`DEFAULT_TIMEOUT`** (`float`) –

  Default timeout for requests towards the remote process, in seconds.
- **`InputFileContentsType`** –

  Structure to represent aria2 input files.
- **`JSONRPC_CODES`** –

  JSON-RPC error codes and their corresponding messages.
- **`JSONRPC_INTERNAL_ERROR`** –

  Internal JSON-RPC error.
- **`JSONRPC_INVALID_PARAMS`** –

  Invalid method parameter(s).
- **`JSONRPC_INVALID_REQUEST`** –

  The JSON sent is not a valid Request object.
- **`JSONRPC_METHOD_NOT_FOUND`** –

  The method does not exist / is not available.
- **`JSONRPC_PARSER_ERROR`** –

  Invalid JSON was received by the server. An error occurred on the server while parsing the JSON text.
- **`Multicalls2Type`** –

  Type for multicall2 method: a list of tuples composed of method name and parameters.
- **`NOTIFICATION_BT_COMPLETE`** –

  Notification sent when a BitTorrent download is completed.
- **`NOTIFICATION_COMPLETE`** –

  Notification sent when a download is completed.
- **`NOTIFICATION_ERROR`** –

  Notification sent when a download encounters an error.
- **`NOTIFICATION_PAUSE`** –

  Notification sent when a download is paused.
- **`NOTIFICATION_START`** –

  Notification sent when a download starts.
- **`NOTIFICATION_STOP`** –

  Notification sent when a download is stopped.
- **`NOTIFICATION_TYPES`** –

  List of notification types sent by the remote process.
- **`OperationResult`** –

  API operations return booleans or client exceptions.
- **`OptionType`** –

  Union of types for option values.
- **`OptionsType`** –

  A type for parameters received options.
- **`commands`** –

  The available CLI commands.

## CallReturnType

```
CallReturnType = dict | list | str | int
```

Type for the return value of a JSON-RPC call.

## CallsType

```
CallsType = list[tuple[str, list[Any], str | int]]
```

Type for batch\_call method: a list of tuples composed of method name, parameters and ID.

## DEFAULT\_HOST

```
DEFAULT_HOST = 'http://localhost'
```

Default host for the remote process.

## DEFAULT\_ID

```
DEFAULT_ID = -1
```

Default ID for JSON-RPC calls. It is used when no ID is provided by the user.

## DEFAULT\_PATH

```
DEFAULT_PATH = '/jsonrpc'
```

Default JSON-RPC path for the remote process.

## DEFAULT\_PORT

```
DEFAULT_PORT = 6800
```

Default port for the remote process.

## DEFAULT\_TIMEOUT

```
DEFAULT_TIMEOUT: float = 60.0
```

Default timeout for requests towards the remote process, in seconds.

## InputFileContentsType

```
InputFileContentsType = list[
    tuple[list[str], dict[str, str]]
]
```

Structure to represent aria2 input files.

## JSONRPC\_CODES

```
JSONRPC_CODES = {
    JSONRPC_PARSER_ERROR: "Invalid JSON was received by the server.",
    JSONRPC_INVALID_REQUEST: "The JSON sent is not a valid Request object.",
    JSONRPC_METHOD_NOT_FOUND: "The method does not exist / is not available.",
    JSONRPC_INVALID_PARAMS: "Invalid method parameter(s).",
    JSONRPC_INTERNAL_ERROR: "Internal JSON-RPC error.",
}
```

JSON-RPC error codes and their corresponding messages.

## JSONRPC\_INTERNAL\_ERROR

```
JSONRPC_INTERNAL_ERROR = -32603
```

Internal JSON-RPC error.

## JSONRPC\_INVALID\_PARAMS

```
JSONRPC_INVALID_PARAMS = -32602
```

Invalid method parameter(s).

## JSONRPC\_INVALID\_REQUEST

```
JSONRPC_INVALID_REQUEST = -32600
```

The JSON sent is not a valid Request object.

## JSONRPC\_METHOD\_NOT\_FOUND

```
JSONRPC_METHOD_NOT_FOUND = -32601
```

The method does not exist / is not available.

## JSONRPC\_PARSER\_ERROR

```
JSONRPC_PARSER_ERROR = -32700
```

Invalid JSON was received by the server. An error occurred on the server while parsing the JSON text.

## Multicalls2Type

```
Multicalls2Type = list[tuple[str, list[Any]]]
```

Type for multicall2 method: a list of tuples composed of method name and parameters.

## NOTIFICATION\_BT\_COMPLETE

```
NOTIFICATION_BT_COMPLETE = 'aria2.onBtDownloadComplete'
```

Notification sent when a BitTorrent download is completed.

## NOTIFICATION\_COMPLETE

```
NOTIFICATION_COMPLETE = 'aria2.onDownloadComplete'
```

Notification sent when a download is completed.

## NOTIFICATION\_ERROR

```
NOTIFICATION_ERROR = 'aria2.onDownloadError'
```

Notification sent when a download encounters an error.

## NOTIFICATION\_PAUSE

```
NOTIFICATION_PAUSE = 'aria2.onDownloadPause'
```

Notification sent when a download is paused.

## NOTIFICATION\_START

```
NOTIFICATION_START = 'aria2.onDownloadStart'
```

Notification sent when a download starts.

## NOTIFICATION\_STOP

```
NOTIFICATION_STOP = 'aria2.onDownloadStop'
```

Notification sent when a download is stopped.

## NOTIFICATION\_TYPES

```
NOTIFICATION_TYPES = [
    NOTIFICATION_START,
    NOTIFICATION_PAUSE,
    NOTIFICATION_STOP,
    NOTIFICATION_COMPLETE,
    NOTIFICATION_ERROR,
    NOTIFICATION_BT_COMPLETE,
]
```

List of notification types sent by the remote process.

## OperationResult

```
OperationResult = bool | ClientException
```

API operations return booleans or client exceptions.

## OptionType

```
OptionType = str | int | bool | float | list[str] | None
```

Union of types for option values.

## OptionsType

```
OptionsType = Options | dict
```

A type for parameters received options.

## commands

```
commands = {
    None: top,
    "show": show,
    "list": list_downloads,
    "top": top,
    "call": call,
    "add": add,
    "add-magnet": add_magnets,
    "add-magnets": add_magnets,
    "add-torrent": add_torrents,
    "add-torrents": add_torrents,
    "add-metalink": add_metalinks,
    "add-metalinks": add_metalinks,
    "pause": pause,
    "stop": pause,
    "resume": resume,
    "start": resume,
    "remove": remove,
    "rm": remove,
    "del": remove,
    "delete": remove,
    "purge": purge,
    "autopurge": purge,
    "autoclear": purge,
    "autoremove": purge,
    "listen": listen,
}
```

The available CLI commands.

## API

```
API(client: Client | None = None)
```

A class providing high-level methods to interact with a remote aria2c process.

This class is instantiated with a reference to a [`Client`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Client</span>") instance. It then uses this client to call remote procedures, or remote methods. While the client methods reflect exactly what aria2c is providing through JSON-RPC, this class's methods allow for easier / faster control of the remote process. It also wraps the information the client retrieves in Python object, like [`Download`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Download> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Download</span>"), allowing for even more Pythonic interactions, without worrying about payloads, responses, JSON, etc..

Methods that accept downloads also accept GID strings. Lists of downloads can contain both GID strings and [`Download`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Download> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Download</span>") objects.

Parameters:

- ### **`client`**

  (`Client | None`, default: `None` ) –

  An instance of the [aria2p.Client](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Client</span>") class.

Methods:

- **`add`** –

  Add a download (guess its type).
- **`add_magnet`** –

  Add a download with a Magnet URI.
- **`add_metalink`** –

  Add a download with a Metalink file.
- **`add_torrent`** –

  Add a download with a torrent file (usually .torrent extension).
- **`add_uris`** –

  Add a download with a URL (or more).
- **`autopurge`** –

  Purge completed, removed or failed downloads from the queue.
- **`check_engine`** –

  Refresh the connected engine's identity and capabilities.
- **`copy_files`** –

  Copy downloaded files to another directory.
- **`get_download`** –

  Get a [`Download`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Download> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Download</span>") object thanks to its GID.
- **`get_downloads`** –

  Get a list of [`Download`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Download> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Download</span>") object thanks to their GIDs.
- **`get_global_options`** –

  Get the global options.
- **`get_options`** –

  Get options for each of the given downloads.
- **`get_stats`** –

  Get the stats of the remote aria2c process.
- **`listen_to_notifications`** –

  Start listening to aria2 notifications via WebSocket.
- **`move`** –

  Move a download in the queue, relatively to its current position.
- **`move_down`** –

  Move a download down in the queue.
- **`move_files`** –

  Move downloaded files to another directory.
- **`move_to`** –

  Move a download in the queue, with absolute positioning.
- **`move_to_bottom`** –

  Move a download to the bottom of the queue.
- **`move_to_top`** –

  Move a download to the top of the queue.
- **`move_up`** –

  Move a download up in the queue.
- **`parse_input_file`** –

  Parse a file with URIs or an aria2c input file.
- **`pause`** –

  Pause the given (active) downloads.
- **`pause_all`** –

  Pause all (active) downloads.
- **`purge`** –

  Purge completed, removed or failed downloads from the queue.
- **`remove`** –

  Remove the given downloads from the list.
- **`remove_all`** –

  Remove all downloads from the list.
- **`remove_files`** –

  Remove downloaded files.
- **`resume`** –

  Resume (unpause) the given downloads.
- **`resume_all`** –

  Resume (unpause) all downloads.
- **`retry_downloads`** –

  Resume failed downloads from where they left off with new GIDs.
- **`search`** –

  Select downloads by name patterns and exact field values.
- **`set_global_options`** –

  Set global options.
- **`set_options`** –

  Set options for specific downloads.
- **`split_input_file`** –

  Helper to split downloads in an input file.
- **`stop_listening`** –

  Stop listening to notifications.

Attributes:

- **`client`** –

  A JSON-RPC client.
- **`engine`** (`Engine`) –

  Return the connected engine's identity and capabilities.
- **`listener`** (`Thread | None`) –

  A thread listening to aria2 notifications.

### client

```
client = client or Client()
```

A JSON-RPC client.

### engine

```
engine: Engine
```

Return the connected engine's identity and capabilities.

Detection calls `getVersion` on first access and caches the result for the client's endpoint and secret. Constructing an API does not connect. Call `check_engine()` after replacing the daemon at the same endpoint. aria2-next releases before 3.1.0 raise `ValueError`.

### listener

```
listener: Thread | None = None
```

A thread listening to aria2 notifications.

### add

```
add(
    uri: str | Path,
    options: OptionsType | None = None,
    position: int | None = None,
) -> list[Download]
```

Add a download (guess its type).

If the provided URI is in fact a file-path, and is neither a torrent or a metalink, then we read its lines and try to add each line as a download, recursively.

Parameters:

- #### **`uri`**

  (`str | Path`) –

  The URI or file-path to add.
- #### **`options`**

  (`OptionsType | None`, default: `None` ) –

  An instance of the [`Options`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Options</span>") class or a dictionary containing aria2c options to create the download with.
- #### **`position`**

  (`int | None`, default: `None` ) –

  The position where to insert the new download in the queue. Start at 0 (top).

Returns:

- `list[Download]` –

  The created downloads.

### add\_magnet

```
add_magnet(
    magnet_uri: str,
    options: OptionsType | None = None,
    position: int | None = None,
) -> Download
```

Add a download with a Magnet URI.

Parameters:

- #### **`magnet_uri`**

  (`str`) –

  The Magnet URI.
- #### **`options`**

  (`OptionsType | None`, default: `None` ) –

  An instance of the [`Options`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Options</span>") class or a dictionary containing aria2c options to create the download with.
- #### **`position`**

  (`int | None`, default: `None` ) –

  The position where to insert the new download in the queue. Start at 0 (top).

Raises:

- `ValueError` –

  An option name or value is invalid, or the option is unavailable for this operation.

Returns:

- `Download` –

  The newly created download object.

### add\_metalink

```
add_metalink(
    metalink_file_path: str | Path,
    options: OptionsType | None = None,
    position: int | None = None,
) -> list[Download]
```

Add a download with a Metalink file.

Parameters:

- #### **`metalink_file_path`**

  (`str | Path`) –

  The path to the Metalink file.
- #### **`options`**

  (`OptionsType | None`, default: `None` ) –

  An instance of the [`Options`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Options</span>") class or a dictionary containing aria2c options to create the download with.
- #### **`position`**

  (`int | None`, default: `None` ) –

  The position where to insert the new download in the queue. Start at 0 (top).

Raises:

- `ValueError` –

  An option name or value is invalid, or the option is unavailable for this operation.

Returns:

- `list[Download]` –

  The newly created download objects.

### add\_torrent

```
add_torrent(
    torrent_file_path: str | Path,
    uris: list[str] | None = None,
    options: OptionsType | None = None,
    position: int | None = None,
) -> Download
```

Add a download with a torrent file (usually .torrent extension).

Parameters:

- #### **`torrent_file_path`**

  (`str | Path`) –

  The path to the torrent file.
- #### **`uris`**

  (`list[str] | None`, default: `None` ) –

  A list of URIs used for Web-seeding.
- #### **`options`**

  (`OptionsType | None`, default: `None` ) –

  An instance of the [`Options`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Options</span>") class or a dictionary containing aria2c options to create the download with.
- #### **`position`**

  (`int | None`, default: `None` ) –

  The position where to insert the new download in the queue. Start at 0 (top).

Raises:

- `ValueError` –

  An option name or value is invalid, or the option is unavailable for this operation.

Returns:

- `Download` –

  The newly created download object.

### add\_uris

```
add_uris(
    uris: list[str],
    options: OptionsType | None = None,
    position: int | None = None,
) -> Download
```

Add a download with a URL (or more).

Parameters:

- #### **`uris`**

  (`list[str]`) –

  A list of URIs that point to the same resource.
- #### **`options`**

  (`OptionsType | None`, default: `None` ) –

  An instance of the `Options` class or a dictionary containing aria2c options to create the download with.
- #### **`position`**

  (`int | None`, default: `None` ) –

  The position where to insert the new download in the queue. Start at 0 (top).

Raises:

- `ValueError` –

  An option name or value is invalid, or the option is unavailable for this operation.

Returns:

- `Download` –

  The newly created download object.

### autopurge

```
autopurge() -> bool
```

Purge completed, removed or failed downloads from the queue.

Deprecated. Use [`purge`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.API.purge> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">purge</span>") instead.

Returns:

- `bool` –

  Success or failure of the operation.

### check\_engine

```
check_engine() -> Engine
```

Refresh the connected engine's identity and capabilities.

Call this method after restarting or replacing the daemon at the same endpoint. Detection calls `getVersion` immediately. If detection fails, the cache stays empty and the next `engine` access retries detection.

Raises:

- `ValueError` –

  The daemon reports an unsupported engine or version.

Returns:

- `Engine` –

  The newly detected engine.

### copy\_files

```
copy_files(
    downloads: Sequence[str | Download],
    to_directory: str | Path,
    force: bool = False,
) -> list[bool]
```

Copy downloaded files to another directory.

Disk operations are only supported for localhost connections.

Parameters:

- #### **`downloads`**

  (`Sequence[str | Download]`) –

  The GIDs or download objects whose files to copy.
- #### **`to_directory`**

  (`str | Path`) –

  The target directory to copy files into.
- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to move files even if download is not complete.

Returns:

- `list[bool]` –

  Success or failure of the operation for each given download.

### get\_download

```
get_download(gid: str) -> Download
```

Get a [`Download`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Download> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Download</span>") object thanks to its GID.

Parameters:

- #### **`gid`**

  (`str`) –

  The GID of the download to get.

Returns:

- `Download` –

  The retrieved download object.

### get\_downloads

```
get_downloads(
    gids: list[str] | None = None,
) -> list[Download]
```

Get a list of [`Download`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Download> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Download</span>") object thanks to their GIDs.

Parameters:

- #### **`gids`**

  (`list[str] | None`, default: `None` ) –

  The GIDs of the downloads to get. If None, return all the downloads.

Returns:

- `list[Download]` –

  The retrieved download objects.

### get\_global\_options

```
get_global_options() -> Options
```

Get the global options.

Returns:

- `Options` –

  The global aria2c options.

### get\_options

```
get_options(
    downloads: Sequence[str | Download],
) -> list[Options]
```

Get options for each of the given downloads.

Parameters:

- #### **`downloads`**

  (`Sequence[str | Download]`) –

  The GIDs or download objects to get options for.

Returns:

- `list[Options]` –

  Options object for each given download.

### get\_stats

```
get_stats() -> Stats
```

Get the stats of the remote aria2c process.

Returns:

- `Stats` –

  The global stats returned by the remote process.

### listen\_to\_notifications

```
listen_to_notifications(
    threaded: bool = False,
    on_download_start: Callable | None = None,
    on_download_pause: Callable | None = None,
    on_download_stop: Callable | None = None,
    on_download_complete: Callable | None = None,
    on_download_error: Callable | None = None,
    on_bt_download_complete: Callable | None = None,
    timeout: int = 5,
    handle_signals: bool = True,
) -> None
```

Start listening to aria2 notifications via WebSocket.

This method differs from [`Client.listen_to_notifications`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.listen_to_notifications> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">listen_to_notifications</span>") in that it expects callbacks accepting two arguments, `api` and `gid`, instead of only `gid`. Accepting `api` allows to use the high-level methods of the [`API`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.API> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">API</span>") class.

Stop listening to notifications with the [`API.stop_listening`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.API.stop_listening> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">stop_listening</span>") method.

Parameters:

- #### **`threaded`**

  (`bool`, default: `False` ) –

  Whether to start the listening loop in a thread or not (non-blocking or blocking).
- #### **`on_download_start`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onDownloadStart` event.
- #### **`on_download_pause`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onDownloadPause` event.
- #### **`on_download_stop`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onDownloadStop` event.
- #### **`on_download_complete`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onDownloadComplete` event.
- #### **`on_download_error`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onDownloadError` event.
- #### **`on_bt_download_complete`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onBtDownloadComplete` event.
- #### **`timeout`**

  (`int`, default: `5` ) –

  Timeout when waiting for data to be received. Use a small value for faster reactivity when stopping to listen. Default is 5 seconds.
- #### **`handle_signals`**

  (`bool`, default: `True` ) –

  Whether to add signal handlers to gracefully stop the loop on SIGTERM and SIGINT.

### move

```
move(download: str | Download, pos: int) -> int
```

Move a download in the queue, relatively to its current position.

Parameters:

- #### **`download`**

  (`str | Download`) –

  The GID or download object to move.
- #### **`pos`**

  (`int`) –

  The relative position (1 to move down, -1 to move up, -2 to move up two times, etc.).

Returns:

- `int` –

  The new position of the download.

### move\_down

```
move_down(download: str | Download, pos: int = 1) -> int
```

Move a download down in the queue.

Parameters:

- #### **`download`**

  (`str | Download`) –

  The GID or download object to move.
- #### **`pos`**

  (`int`, default: `1` ) –

  Number of times to move down. With negative values, will move up (use move or move\_up instead).

Returns:

- `int` –

  The new position of the download.

### move\_files

```
move_files(
    downloads: Sequence[str | Download],
    to_directory: str | Path,
    force: bool = False,
) -> list[bool]
```

Move downloaded files to another directory.

Disk operations are only supported for localhost connections. With `force=True`, active downloads are paused while their files and aria2 control file are moved. Their output directory is changed before resuming. Downloads that were already paused remain paused. Existing destination files are not overwritten when moving an unfinished download.

aria2-next moves unfinished downloads through its native RPC instead of manipulating resume files.

Parameters:

- #### **`downloads`**

  (`Sequence[str | Download]`) –

  The GIDs or download objects whose files to move.
- #### **`to_directory`**

  (`str | Path`) –

  The target directory to move files to.
- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to move unfinished downloads and change their output directory.

Returns:

- `list[bool]` –

  Success or failure of the operation for each given download.

Raises:

- `TimeoutError` –

  If an active download does not pause within ten seconds.
- `FileExistsError` –

  If an unfinished download would overwrite existing files.
- `ValueError` –

  If the destination is inside a directory being moved.
- `OSError` –

  If moving files fails.
- `ClientException` –

  If updating the download in aria2 fails.

### move\_to

```
move_to(download: str | Download, pos: int) -> int
```

Move a download in the queue, with absolute positioning.

Parameters:

- #### **`download`**

  (`str | Download`) –

  The GID or download object to move.
- #### **`pos`**

  (`int`) –

  The absolute position in the queue where to move the download. 0 for top, -1 for bottom.

Returns:

- `int` –

  The new position of the download.

### move\_to\_bottom

```
move_to_bottom(download: str | Download) -> int
```

Move a download to the bottom of the queue.

Parameters:

- #### **`download`**

  (`str | Download`) –

  The GID or download object to move.

Returns:

- `int` –

  The new position of the download.

### move\_to\_top

```
move_to_top(download: str | Download) -> int
```

Move a download to the top of the queue.

Parameters:

- #### **`download`**

  (`str | Download`) –

  The GID or download object to move.

Returns:

- `int` –

  The new position of the download.

### move\_up

```
move_up(download: str | Download, pos: int = 1) -> int
```

Move a download up in the queue.

Parameters:

- #### **`download`**

  (`str | Download`) –

  The GID or download object to move.
- #### **`pos`**

  (`int`, default: `1` ) –

  Number of times to move up. With negative values, will move down (use move or move\_down instead).

Returns:

- `int` –

  The new position of the download.

### parse\_input\_file

```
parse_input_file(
    input_file: str | Path,
) -> InputFileContentsType
```

Parse a file with URIs or an aria2c input file.

Parameters:

- #### **`input_file`**

  (`str | Path`) –

  Path to file with URIs or aria2c input file.

Returns:

- `InputFileContentsType` –

  List of tuples containing list of URIs and dictionary with aria2c options.

### pause

```
pause(
    downloads: Sequence[str | Download], force: bool = False
) -> list[OperationResult]
```

Pause the given (active) downloads.

Parameters:

- #### **`downloads`**

  (`Sequence[str | Download]`) –

  The GIDs or download objects to pause.
- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to pause immediately without contacting servers or not.

Returns:

- `list[OperationResult]` –

  Success or failure of the operation for each given download.

### pause\_all

```
pause_all(force: bool = False) -> bool
```

Pause all (active) downloads.

Parameters:

- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to pause immediately without contacting servers or not.

Returns:

- `bool` –

  Success or failure of the operation to pause all downloads.

### purge

```
purge() -> bool
```

Purge completed, removed or failed downloads from the queue.

Returns:

- `bool` –

  Success or failure of the operation.

### remove

```
remove(
    downloads: Sequence[str | Download],
    force: bool = False,
    files: bool = False,
    clean: bool = True,
) -> list[OperationResult]
```

Remove the given downloads from the list.

Result cleanup waits for active downloads to stop, using the client's timeout.

Parameters:

- #### **`downloads`**

  (`Sequence[str | Download]`) –

  The GIDs or download objects to remove.
- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to force the removal or not.
- #### **`files`**

  (`bool`, default: `False` ) –

  Whether to remove downloads files as well.
- #### **`clean`**

  (`bool`, default: `True` ) –

  Whether to remove the aria2 control file as well.

Returns:

- `list[OperationResult]` –

  Success or failure of the operation for each given download.

### remove\_all

```
remove_all(force: bool = False) -> bool
```

Remove all downloads from the list.

Parameters:

- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to force the removal or not.

Returns:

- `bool` –

  Success or failure of the operation to remove all downloads.

### remove\_files

```
remove_files(
    downloads: Sequence[str | Download], force: bool = False
) -> list[bool]
```

Remove downloaded files.

Disk operations are only supported for localhost connections. For remote systems.

Parameters:

- #### **`downloads`**

  (`Sequence[str | Download]`) –

  The GIDs or download objects whose files to remove.
- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to remove files even if download is not complete.

Returns:

- `list[bool]` –

  Success or failure of the operation for each given download.

### resume

```
resume(
    downloads: Sequence[str | Download],
) -> list[OperationResult]
```

Resume (unpause) the given downloads.

Parameters:

- #### **`downloads`**

  (`Sequence[str | Download]`) –

  The GIDs or download objects to resume.

Returns:

- `list[OperationResult]` –

  Success or failure of the operation for each given download.

### resume\_all

```
resume_all() -> bool
```

Resume (unpause) all downloads.

Returns:

- `bool` –

  Success or failure of the operation to resume all downloads.

### retry\_downloads

```
retry_downloads(
    downloads: Sequence[str | Download], clean: bool = False
) -> list[OperationResult]
```

Resume failed downloads from where they left off with new GIDs.

Parameters:

- #### **`downloads`**

  (`Sequence[str | Download]`) –

  The GIDs or download objects to retry.
- #### **`clean`**

  (`bool`, default: `False` ) –

  Whether to remove the aria2 control file as well.

Returns:

- `list[OperationResult]` –

  Success or failure of the operation for each given download.

### search

```
search(
    patterns: list[str] | None = None,
    *,
    filters: dict[str, object] | None = None,
    downloads: Sequence[Download] | None = None,
) -> list[Download]
```

Select downloads by name patterns and exact field values.

Patterns search the download name with case-insensitive regular expressions. Use `(?-i:...)` for case-sensitive matching within a pattern. Patterns are combined with OR. Every field filter must also match. Without name patterns, only field filters restrict the results. With no criteria, return all downloads in their original order.

Parameters:

- #### **`patterns`**

  (`list[str] | None`, default: `None` ) –

  Case-insensitive regular expressions for names. Any expression in the list can match.
- #### **`filters`**

  (`dict[str, object] | None`, default: `None` ) –

  Exact values for local scalar Download properties, such as status, total\_length, dir, or is\_torrent. Use Python property names in snake\_case. String values also match the property's string representation; boolean strings accept true and false without regard to case.
- #### **`downloads`**

  (`Sequence[Download] | None`, default: `None` ) –

  Downloads to search. If None, retrieve all current downloads.

Raises:

- `ValueError` –

  If a regular expression is invalid or a filter field is unsupported.

Returns:

- `list[Download]` –

  The matching downloads, ready to pass to an API action such as pause or resume.

### set\_global\_options

```
set_global_options(options: OptionsType) -> bool
```

Set global options.

Parameters:

- #### **`options`**

  (`OptionsType`) –

  An instance of the [`Options`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Options</span>") class or a dictionary containing aria2c options to create the download with.

Raises:

- `ValueError` –

  An option name or value is invalid, or the option is unavailable for this operation.

Returns:

- `bool` –

  Success or failure of the operation for changing global options.

### set\_options

```
set_options(
    options: OptionsType,
    downloads: Sequence[str | Download],
) -> list[bool]
```

Set options for specific downloads.

Parameters:

- #### **`options`**

  (`OptionsType`) –

  An instance of the [`Options`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Options</span>") class or a dictionary containing aria2c options to create the download with.
- #### **`downloads`**

  (`Sequence[str | Download]`) –

  The GIDs or download objects to set options for.

Raises:

- `ValueError` –

  An option name or value is invalid, or the option is unavailable for this operation.

Returns:

- `list[bool]` –

  Success or failure of the operation for changing options for each given download.

### split\_input\_file

```
split_input_file(
    lines: list[str] | TextIO,
) -> Iterator[list[str]]
```

Helper to split downloads in an input file.

Parameters:

- #### **`lines`**

  (`list[str] | TextIO`) –

  The lines of the input file.

Yields:

- `list[str]` –

  list\[str\]: Blocks of lines.

### stop\_listening

```
stop_listening() -> None
```

Stop listening to notifications.

If the listening loop was threaded, this method will wait for the thread to finish. The time it takes for the thread to finish will depend on the timeout given while calling [`listen_to_notifications`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.API.listen_to_notifications> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">listen_to_notifications</span>").

## BitTorrent

```
BitTorrent(struct: dict)
```

Information retrieved from a torrent file.

Parameters:

- ### **`struct`**

  (`dict`) –

  A dictionary Python object returned by the JSON-RPC client.

Attributes:

- **`announce_list`** (`list[list[str]] | None`) –

  List of lists of announce URIs.
- **`comment`** (`str | None`) –

  Return the comment of the torrent.
- **`creation_date`** (`datetime`) –

  Return the creation time of the torrent.
- **`info`** (`dict | None`) –

  Struct which contains data from Info dictionary.
- **`mode`** (`str | None`) –

  File mode of the torrent.

### announce\_list

```
announce_list: list[list[str]] | None
```

List of lists of announce URIs.

If the torrent contains announce and no announce-list, announce is converted to the announce-list format.

Returns:

- `list[list[str]] | None` –

  The announce URIs.

### comment

```
comment: str | None
```

Return the comment of the torrent.

comment.utf-8 is used if available.

Returns:

- `str | None` –

  The torrent's comment.

### creation\_date

```
creation_date: datetime
```

Return the creation time of the torrent.

The value is an integer since the epoch, measured in seconds.

Returns:

- `datetime` –

  The creation date.

### info

```
info: dict | None
```

Struct which contains data from Info dictionary.

It contains the `name` key: name in info dictionary. `name.utf-8` is used if available.

Returns:

- `dict | None` –

  The torrent's info.

### mode

```
mode: str | None
```

File mode of the torrent.

The value is either single or multi.

Returns:

- `str | None` –

  The file mode.

## Client

```
Client(
    host: str = DEFAULT_HOST,
    port: int = DEFAULT_PORT,
    secret: str = "",
    timeout: float = DEFAULT_TIMEOUT,
    path: str = DEFAULT_PATH,
)
```

The JSON-RPC client class.

In this documentation, all the following terms refer to the same entity, the remote aria2c process: remote process, remote server, server, daemon process, background process, remote.

This class implements method to communicate with a daemon aria2c process through the JSON-RPC protocol. Each method offered by the aria2c process is implemented in this class, in snake\_case instead of camelCase (example: add\_uri instead of addUri).

The class defines a `METHODS` variable which contains the names of the available methods.

The class is instantiated using an address and port, and optionally a secret token. The token is never passed as a method argument.

The class provides utility methods:

- `call`, which performs a JSON-RPC call for a single method;
- `batch_call`, which performs a JSON-RPC call for a list of methods;
- `multicall2`, which is an equivalent of multicall, but easier to use;
- `post`, which is responsible for actually sending a payload to the remote process using a POST request;
- `get_payload`, which is used to build payloads;
- `get_params`, which is used to build list of parameters.

Parameters:

- ### **`host`**

  (`str`, default: `DEFAULT_HOST` ) –

  The remote process address.
- ### **`port`**

  (`int`, default: `DEFAULT_PORT` ) –

  The remote process port.
- ### **`secret`**

  (`str`, default: `''` ) –

  The secret token.
- ### **`timeout`**

  (`float`, default: `DEFAULT_TIMEOUT` ) –

  The timeout to use for requests towards the remote server.
- ### **`path`**

  (`str`, default: `DEFAULT_PATH` ) –

  The JSON-RPC path, with or without a leading slash. Use an empty string or `/` for the server root.

Methods:

- **`add_metalink`** –

  Add a Metalink download.
- **`add_torrent`** –

  Add a BitTorrent download.
- **`add_uri`** –

  Add a new download.
- **`batch_call`** –

  Call multiple methods in one request.
- **`call`** –

  Call a single JSON-RPC method.
- **`change_global_option`** –

  Change the global options dynamically.
- **`change_option`** –

  Change a download options dynamically.
- **`change_position`** –

  Change position of a download.
- **`change_uri`** –

  Remove the URIs in `del_uris` from and appends the URIs in `add_uris` to download denoted by gid.
- **`force_pause`** –

  Force pause a download.
- **`force_pause_all`** –

  Force pause all active/waiting downloads.
- **`force_remove`** –

  Force remove a download.
- **`force_shutdown`** –

  Force shutdown aria2.
- **`get_files`** –

  Return file list of a download.
- **`get_global_option`** –

  Return the global options.
- **`get_global_stat`** –

  Return global statistics such as the overall download and upload speeds.
- **`get_option`** –

  Return options of a download.
- **`get_params`** –

  Build the list of parameters.
- **`get_payload`** –

  Build a payload.
- **`get_peers`** –

  Return peers list of a download.
- **`get_servers`** –

  Return servers currently connected for a download.
- **`get_session_info`** –

  Return session information.
- **`get_uris`** –

  Return URIs used in a download.
- **`get_version`** –

  Return aria2 version and the list of enabled features.
- **`list_methods`** –

  Return the available RPC methods.
- **`list_notifications`** –

  Return all the available RPC notifications.
- **`listen_to_notifications`** –

  Start listening to aria2 notifications via WebSocket.
- **`move_download`** –

  Move an unfinished download through aria2-next's native RPC.
- **`multicall`** –

  Call multiple methods in a single request.
- **`multicall2`** –

  Call multiple methods in one request.
- **`pause`** –

  Pause a download.
- **`pause_all`** –

  Pause all active/waiting downloads.
- **`post`** –

  Send a POST request to the server.
- **`purge_download_result`** –

  Purge completed/error/removed downloads from memory.
- **`remove`** –

  Remove a download.
- **`remove_download_result`** –

  Remove a completed/error/removed download from memory.
- **`res_or_raise`** –

  Return the result of the response, or raise an error with code and message.
- **`response_as_exception`** –

  Transform the response as a [`ClientException`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.ClientException> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">ClientException</span>") instance and return it.
- **`save_session`** –

  Save the current session to a file.
- **`shutdown`** –

  Shutdown aria2.
- **`stop_listening`** –

  Stop listening to notifications.
- **`tell_active`** –

  Return the list of active downloads.
- **`tell_status`** –

  Tell status of a download.
- **`tell_stopped`** –

  Return the list of stopped downloads.
- **`tell_waiting`** –

  Return the list of waiting downloads.
- **`unpause`** –

  Resume a download.
- **`unpause_all`** –

  Resume all downloads.

Attributes:

- **`ADD_METALINK`** –

  Method name for the `add_metalink` method.
- **`ADD_TORRENT`** –

  Method name for the `add_torrent` method.
- **`ADD_URI`** –

  Method name for the `add_uri` method.
- **`CHANGE_GLOBAL_OPTION`** –

  Method name for the `change_global_option` method.
- **`CHANGE_OPTION`** –

  Method name for the `change_option` method.
- **`CHANGE_POSITION`** –

  Method name for the `change_position` method.
- **`CHANGE_URI`** –

  Method name for the `change_uri` method.
- **`FORCE_PAUSE`** –

  Method name for the `force_pause` method.
- **`FORCE_PAUSE_ALL`** –

  Method name for the `force_pause_all` method.
- **`FORCE_REMOVE`** –

  Method name for the `force_remove` method.
- **`FORCE_SHUTDOWN`** –

  Method name for the `force_shutdown` method.
- **`GET_FILES`** –

  Method name for the `get_files` method.
- **`GET_GLOBAL_OPTION`** –

  Method name for the `get_global_option` method.
- **`GET_GLOBAL_STAT`** –

  Method name for the `get_global_stat` method.
- **`GET_OPTION`** –

  Method name for the `get_option` method.
- **`GET_PEERS`** –

  Method name for the `get_peers` method.
- **`GET_SERVERS`** –

  Method name for the `get_servers` method.
- **`GET_SESSION_INFO`** –

  Method name for the `get_session_info` method.
- **`GET_URIS`** –

  Method name for the `get_uris` method.
- **`GET_VERSION`** –

  Method name for the `get_version` method.
- **`LIST_METHODS`** –

  Method name for the `list_methods` method.
- **`LIST_NOTIFICATIONS`** –

  Method name for the `list_notifications` method.
- **`METHODS`** (`list[str]`) –

  RPC method names with explicit client wrappers.
- **`MOVE_DOWNLOAD`** –

  Method name for the aria2-next `move_download` method.
- **`MULTICALL`** –

  Method name for the `multicall` method.
- **`PAUSE`** –

  Method name for the `pause` method.
- **`PAUSE_ALL`** –

  Method name for the `pause_all` method.
- **`PURGE_DOWNLOAD_RESULT`** –

  Method name for the `purge_download_result` method.
- **`REMOVE`** –

  Method name for the `remove` method.
- **`REMOVE_DOWNLOAD_RESULT`** –

  Method name for the `remove_download_result` method.
- **`SAVE_SESSION`** –

  Method name for the `save_session` method.
- **`SHUTDOWN`** –

  Method name for the `shutdown` method.
- **`TELL_ACTIVE`** –

  Method name for the `tell_active` method.
- **`TELL_STATUS`** –

  Method name for the `tell_status` method.
- **`TELL_STOPPED`** –

  Method name for the `tell_stopped` method.
- **`TELL_WAITING`** –

  Method name for the `tell_waiting` method.
- **`UNPAUSE`** –

  Method name for the `unpause` method.
- **`UNPAUSE_ALL`** –

  Method name for the `unpause_all` method.
- **`host`** –

  The remote process address.
- **`listening`** –

  Whether the client is listening to notifications from the remote process or not.
- **`path`** –

  The JSON-RPC path, including a leading slash, used for HTTP requests and WebSocket notifications.
- **`port`** –

  The remote process port.
- **`secret`** –

  The secret token.
- **`server`** (`str`) –

  Return the full remote process / server address.
- **`timeout`** –

  The timeout to use for requests towards the remote server.
- **`ws_server`** (`str`) –

  Return the full WebSocket remote server address.

### ADD\_METALINK

```
ADD_METALINK = 'aria2.addMetalink'
```

Method name for the `add_metalink` method.

### ADD\_TORRENT

```
ADD_TORRENT = 'aria2.addTorrent'
```

Method name for the `add_torrent` method.

### ADD\_URI

```
ADD_URI = 'aria2.addUri'
```

Method name for the `add_uri` method.

### CHANGE\_GLOBAL\_OPTION

```
CHANGE_GLOBAL_OPTION = 'aria2.changeGlobalOption'
```

Method name for the `change_global_option` method.

### CHANGE\_OPTION

```
CHANGE_OPTION = 'aria2.changeOption'
```

Method name for the `change_option` method.

### CHANGE\_POSITION

```
CHANGE_POSITION = 'aria2.changePosition'
```

Method name for the `change_position` method.

### CHANGE\_URI

```
CHANGE_URI = 'aria2.changeUri'
```

Method name for the `change_uri` method.

### FORCE\_PAUSE

```
FORCE_PAUSE = 'aria2.forcePause'
```

Method name for the `force_pause` method.

### FORCE\_PAUSE\_ALL

```
FORCE_PAUSE_ALL = 'aria2.forcePauseAll'
```

Method name for the `force_pause_all` method.

### FORCE\_REMOVE

```
FORCE_REMOVE = 'aria2.forceRemove'
```

Method name for the `force_remove` method.

### FORCE\_SHUTDOWN

```
FORCE_SHUTDOWN = 'aria2.forceShutdown'
```

Method name for the `force_shutdown` method.

### GET\_FILES

```
GET_FILES = 'aria2.getFiles'
```

Method name for the `get_files` method.

### GET\_GLOBAL\_OPTION

```
GET_GLOBAL_OPTION = 'aria2.getGlobalOption'
```

Method name for the `get_global_option` method.

### GET\_GLOBAL\_STAT

```
GET_GLOBAL_STAT = 'aria2.getGlobalStat'
```

Method name for the `get_global_stat` method.

### GET\_OPTION

```
GET_OPTION = 'aria2.getOption'
```

Method name for the `get_option` method.

### GET\_PEERS

```
GET_PEERS = 'aria2.getPeers'
```

Method name for the `get_peers` method.

### GET\_SERVERS

```
GET_SERVERS = 'aria2.getServers'
```

Method name for the `get_servers` method.

### GET\_SESSION\_INFO

```
GET_SESSION_INFO = 'aria2.getSessionInfo'
```

Method name for the `get_session_info` method.

### GET\_URIS

```
GET_URIS = 'aria2.getUris'
```

Method name for the `get_uris` method.

### GET\_VERSION

```
GET_VERSION = 'aria2.getVersion'
```

Method name for the `get_version` method.

### LIST\_METHODS

```
LIST_METHODS = 'system.listMethods'
```

Method name for the `list_methods` method.

### LIST\_NOTIFICATIONS

```
LIST_NOTIFICATIONS = 'system.listNotifications'
```

Method name for the `list_notifications` method.

### METHODS

```
METHODS: list[str] = [
    ADD_URI,
    ADD_TORRENT,
    ADD_METALINK,
    REMOVE,
    FORCE_REMOVE,
    PAUSE,
    PAUSE_ALL,
    FORCE_PAUSE,
    FORCE_PAUSE_ALL,
    UNPAUSE,
    UNPAUSE_ALL,
    TELL_STATUS,
    GET_URIS,
    GET_FILES,
    GET_PEERS,
    GET_SERVERS,
    TELL_ACTIVE,
    TELL_WAITING,
    TELL_STOPPED,
    CHANGE_POSITION,
    CHANGE_URI,
    MOVE_DOWNLOAD,
    GET_OPTION,
    CHANGE_OPTION,
    GET_GLOBAL_OPTION,
    CHANGE_GLOBAL_OPTION,
    GET_GLOBAL_STAT,
    PURGE_DOWNLOAD_RESULT,
    REMOVE_DOWNLOAD_RESULT,
    GET_VERSION,
    GET_SESSION_INFO,
    SHUTDOWN,
    FORCE_SHUTDOWN,
    SAVE_SESSION,
    MULTICALL,
    LIST_METHODS,
    LIST_NOTIFICATIONS,
]
```

RPC method names with explicit client wrappers.

Engine support can differ; aria2-next provides `aria2.moveDownload`.

### MOVE\_DOWNLOAD

```
MOVE_DOWNLOAD = 'aria2.moveDownload'
```

Method name for the aria2-next `move_download` method.

### MULTICALL

```
MULTICALL = 'system.multicall'
```

Method name for the `multicall` method.

### PAUSE

```
PAUSE = 'aria2.pause'
```

Method name for the `pause` method.

### PAUSE\_ALL

```
PAUSE_ALL = 'aria2.pauseAll'
```

Method name for the `pause_all` method.

### PURGE\_DOWNLOAD\_RESULT

```
PURGE_DOWNLOAD_RESULT = 'aria2.purgeDownloadResult'
```

Method name for the `purge_download_result` method.

### REMOVE

```
REMOVE = 'aria2.remove'
```

Method name for the `remove` method.

### REMOVE\_DOWNLOAD\_RESULT

```
REMOVE_DOWNLOAD_RESULT = 'aria2.removeDownloadResult'
```

Method name for the `remove_download_result` method.

### SAVE\_SESSION

```
SAVE_SESSION = 'aria2.saveSession'
```

Method name for the `save_session` method.

### SHUTDOWN

```
SHUTDOWN = 'aria2.shutdown'
```

Method name for the `shutdown` method.

### TELL\_ACTIVE

```
TELL_ACTIVE = 'aria2.tellActive'
```

Method name for the `tell_active` method.

### TELL\_STATUS

```
TELL_STATUS = 'aria2.tellStatus'
```

Method name for the `tell_status` method.

### TELL\_STOPPED

```
TELL_STOPPED = 'aria2.tellStopped'
```

Method name for the `tell_stopped` method.

### TELL\_WAITING

```
TELL_WAITING = 'aria2.tellWaiting'
```

Method name for the `tell_waiting` method.

### UNPAUSE

```
UNPAUSE = 'aria2.unpause'
```

Method name for the `unpause` method.

### UNPAUSE\_ALL

```
UNPAUSE_ALL = 'aria2.unpauseAll'
```

Method name for the `unpause_all` method.

### host

```
host = host
```

The remote process address.

It should include the protocol (http:// or https://) and the IP address or domain name, but not the port.

### listening

```
listening = False
```

Whether the client is listening to notifications from the remote process or not.

### path

```
path = f"/{path.lstrip('/')}"
```

The JSON-RPC path, including a leading slash, used for HTTP requests and WebSocket notifications.

### port

```
port = port
```

The remote process port.

### secret

```
secret = secret
```

The secret token.

### server

```
server: str
```

Return the full remote process / server address.

Returns:

- `str` –

  The server address.

### timeout

```
timeout = timeout
```

The timeout to use for requests towards the remote server.

### ws\_server

```
ws_server: str
```

Return the full WebSocket remote server address.

Returns:

- `str` –

  The WebSocket server address.

### add\_metalink

```
add_metalink(
    metalink: str,
    options: dict | None = None,
    position: int | None = None,
) -> list[str]
```

Add a Metalink download.

This method adds a Metalink download by uploading a ".metalink" file and returns an array of GIDs of newly registered downloads.

Original signature:

```
aria2.addMetalink([secret], metalink[, options[, position]])
```

If [`--rpc-save-upload-metadata`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.rpc_save_upload_metadata> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">rpc_save_upload_metadata</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") is true, the uploaded data is saved as a file named hex string of SHA-1 hash of data plus ".metalink" in the directory specified by [`--dir`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.dir> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">dir</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option. E.g. a file name might be 0a3893293e27ac0490424c06de4d09242215f0a6.metalink. If a file with the same name already exists, it is overwritten! If the file cannot be saved successfully or [`--rpc-save-upload-metadata`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.rpc_save_upload_metadata> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">rpc_save_upload_metadata</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") is false, the downloads added by this method are not saved by [`--save-session`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.save_session> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">save_session</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>").

Parameters:

- #### **`metalink`**

  (`str`) –

  `metalink` is a base64-encoded string which contains the contents of the ".metalink" file.
- #### **`options`**

  (`dict | None`, default: `None` ) –

  `options` is a struct and its members are pairs of option name and value. See [Options](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Options</span>") for more details.
- #### **`position`**

  (`int | None`, default: `None` ) –

  If `position` is given, it must be an integer starting from 0. The new download will be inserted at `position` in the waiting queue. If `position` is omitted or `position` is larger than the current size of the queue, the new download is appended to the end of the queue.

Returns:

- `list[str]` –

  The GID of the created download.

Examples:

**Original JSON-RPC Example**

The following examples add local file file.meta4.

```
>>> import urllib2, json, base64
>>> metalink = base64.b64encode(open("file.meta4").read())
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.addMetalink",
...         "params": [metalink],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> c.read()
'{"id":"qwer","jsonrpc":"2.0","result":["0000000000000001"]}'
```

### add\_torrent

```
add_torrent(
    torrent: str,
    uris: list[str],
    options: dict | None = None,
    position: int | None = None,
) -> str
```

Add a BitTorrent download.

This method adds a BitTorrent download by uploading a ".torrent" file and returns the GID of the newly registered download.

Original signature:

```
aria2.addTorrent([secret], torrent[, uris[, options[, position]]])
```

If you want to add a BitTorrent Magnet URI, use the [`add_uri()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.add_uri> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">add_uri</span>") method instead.

If [`--rpc-save-upload-metadata`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.rpc_save_upload_metadata> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">rpc_save_upload_metadata</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") is true, the uploaded data is saved as a file named as the hex string of SHA-1 hash of data plus ".torrent" in the directory specified by [`--dir`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.dir> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">dir</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option. E.g. a file name might be 0a3893293e27ac0490424c06de4d09242215f0a6.torrent. If a file with the same name already exists, it is overwritten! If the file cannot be saved successfully or [`--rpc-save-upload-metadata`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.rpc_save_upload_metadata> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">rpc_save_upload_metadata</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") is false, the downloads added by this method are not saved by [`--save-session`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.save_session> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">save_session</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>").

Parameters:

- #### **`torrent`**

  (`str`) –

  `torrent` must be a base64-encoded string containing the contents of the ".torrent" file.
- #### **`uris`**

  (`list[str]`) –

  `uris` is an array of URIs (string). `uris` is used for Web-seeding. For single file torrents, the URI can be a complete URI pointing to the resource; if URI ends with /, name in torrent file is added. For multi-file torrents, name and path in torrent are added to form a URI for each file.
- #### **`options`**

  (`dict | None`, default: `None` ) –

  `options` is a struct and its members are pairs of option name and value. See [Options](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Options</span>") for more details.
- #### **`position`**

  (`int | None`, default: `None` ) –

  If `position` is given, it must be an integer starting from 0. The new download will be inserted at `position` in the waiting queue. If `position` is omitted or `position` is larger than the current size of the queue, the new download is appended to the end of the queue.

Returns:

- `str` –

  The GID of the created download.

Examples:

**Original JSON-RPC Example**

The following examples add local file file.torrent.

```
>>> import urllib2, json, base64
>>> torrent = base64.b64encode(open("file.torrent").read())
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "asdf",
...         "method": "aria2.addTorrent",
...         "params": [torrent],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> c.read()
'{"id":"asdf","jsonrpc":"2.0","result":"0000000000000001"}'
```

### add\_uri

```
add_uri(
    uris: list[str],
    options: dict | None = None,
    position: int | None = None,
) -> str
```

Add a new download.

This method adds a new download and returns the GID of the newly registered download.

Original signature:

```
aria2.addUri([secret], uris[, options[, position]])
```

Parameters:

- #### **`uris`**

  (`list[str]`) –

  `uris` is an array of HTTP/FTP/SFTP/BitTorrent URIs (strings) pointing to the same resource. If you mix URIs pointing to different resources, then the download may fail or be corrupted without aria2 complaining. When adding BitTorrent Magnet URIs, uris must have only one element and it should be BitTorrent Magnet URI.
- #### **`options`**

  (`dict | None`, default: `None` ) –

  `options` is a struct and its members are pairs of option name and value. See [Options](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Options</span>") for more details.
- #### **`position`**

  (`int | None`, default: `None` ) –

  If `position` is given, it must be an integer starting from 0. The new download will be inserted at `position` in the waiting queue. If `position` is omitted or `position` is larger than the current size of the queue, the new download is appended to the end of the queue.

Returns:

- `str` –

  The GID of the created download.

Examples:

**Original JSON-RPC Example**

The following example adds [http://example.org/file](<http://example.org/file>):

```
>>> import urllib2, json
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.addUri",
...         "params": [["http://example.org/file"]],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> c.read()
'{"id":"qwer","jsonrpc":"2.0","result":"0000000000000001"}'
```

### batch\_call

```
batch_call(
    calls: CallsType, insert_secret: bool = True
) -> list[CallReturnType]
```

Call multiple methods in one request.

A batch call is simply a list of full payloads, sent at once to the remote process. The differences with a multicall are:

- multicall is a special "system" method, whereas batch\_call is simply the concatenation of several methods
- multicall payloads define the "jsonrpc" and "id" keys only once, whereas these keys are repeated in each part of the batch\_call payload
- as a result of the previous line, you must pass different IDs to the batch\_call methods, whereas the ID in multicall is optional

Parameters:

- #### **`calls`**

  (`CallsType`) –

  A list of tuples composed of method name, parameters and ID.
- #### **`insert_secret`**

  (`bool`, default: `True` ) –

  Whether to insert the secret token in the parameters or not.

Returns:

- `list[CallReturnType]` –

  The results for each call in the batch.

### call

```
call(
    method: str,
    params: list[Any] | None = None,
    msg_id: int | str | None = None,
    insert_secret: bool = True,
) -> CallReturnType
```

Call a single JSON-RPC method.

Parameters:

- #### **`method`**

  (`str`) –

  The method name. You can use the constant defined in [`Client`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Client</span>").
- #### **`params`**

  (`list[Any] | None`, default: `None` ) –

  A list of parameters.
- #### **`msg_id`**

  (`int | str | None`, default: `None` ) –

  The ID of the call, sent back with the server's answer.
- #### **`insert_secret`**

  (`bool`, default: `True` ) –

  Whether to insert the secret token in the parameters or not.

Returns:

- `CallReturnType` –

  The answer from the server, as a Python object.

### change\_global\_option

```
change_global_option(options: dict) -> str
```

Change the global options dynamically.

Original signature:

```
aria2.changeGlobalOption([secret], options)
```

Parameters:

- #### **`options`**

  (`dict`) –

  The following options are available:

  - `bt-max-open-files`
  - `download-result`
  - `keep-unfinished-download-result`
  - `log`
  - `log-level`
  - `max-concurrent-downloads`
  - `max-download-result`
  - `max-overall-download-limit`
  - `max-overall-upload-limit`
  - `optimize-concurrent-downloads`
  - `save-cookies`
  - `save-session`
  - `server-stat-of`

  In addition, options listed in the Input File subsection are available, except for following options: `checksum`, `index-out`, `out`, `pause` and `select-file`.

  With the log option, you can dynamically start logging or change log file. To stop logging, specify an empty string ("") as the parameter value. Note that log file is always opened in append mode.

Returns:

- `str` –

  `"OK"` for success.

### change\_option

```
change_option(gid: str, options: dict) -> str
```

Change a download options dynamically.

Original signature:

```
aria2.changeOption([secret], gid, options)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to change options of.
- #### **`options`**

  (`dict`) –

  The options listed in Input File subsection are available, except for following options:

  - `dry-run`
  - `metalink-base-uri`
  - `parameterized-uri`
  - `pause`
  - `piece-length`
  - `rpc-save-upload-metadata`

  Except for the following options, changing the other options of active download makes it restart (restart itself is managed by aria2, and no user intervention is required):

  - `bt-max-peers`
  - `bt-request-peer-speed-limit`
  - `bt-remove-unselected-file`
  - `force-save`
  - `max-download-limit`
  - `max-upload-limit`

Returns:

- `str` –

  `"OK"` for success.

Examples:

**Original JSON-RPC Example**

The following examples set the max-download-limit option to 20K for the download GID\#0000000000000001.

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.changeOption",
...         "params": ["0000000000000001", {"max-download-limit": "10K"}],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer', u'jsonrpc': u'2.0', u'result': u'OK'}
```

### change\_position

```
change_position(gid: str, pos: int, how: str) -> int
```

Change position of a download.

This method changes the position of the download denoted by `gid` in the queue.

Original signature:

```
aria2.changePosition([secret], gid, pos, how)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to change the position of.
- #### **`pos`**

  (`int`) –

  An integer.
- #### **`how`**

  (`str`) –

  `POS_SET`, `POS_CUR` or `POS_END`.

  - If `how` is `POS_SET`, it moves the download to a position relative to the beginning of the queue.
  - If `how` is `POS_CUR`, it moves the download to a position relative to the current position.
  - If `how` is `POS_END`, it moves the download to a position relative to the end of the queue.
  - If the destination position is less than 0 or beyond the end of the queue, it moves the download to the beginning or the end of the queue respectively.

  For example, if GID\#0000000000000001 is currently in position 3, `change_position('0000000000000001', -1, 'POS_CUR')` will change its position to 2. Additionally `change_position('0000000000000001', 0, 'POS_SET')` will change its position to 0 (the beginning of the queue).

Returns:

- `int` –

  An integer denoting the resulting position.

Examples:

**Original JSON-RPC Example**

The following examples move the download GID\#0000000000000001 to the front of the queue.

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.changePosition",
...         "params": ["0000000000000001", 0, "POS_SET"],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer', u'jsonrpc': u'2.0', u'result': 0}
```

### change\_uri

```
change_uri(
    gid: str,
    file_index: int,
    del_uris: list[str],
    add_uris: list[str],
    position: int | None = None,
) -> list[int]
```

Remove the URIs in `del_uris` from and appends the URIs in `add_uris` to download denoted by gid.

Original signature:

```
aria2.changeUri([secret], gid, fileIndex, delUris, addUris[, position])
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to change URIs of.
- #### **`file_index`**

  (`int`) –

  Used to select which file to remove/attach given URIs. `file_index` is 1-based.
- #### **`del_uris`**

  (`list[str]`) –

  List of strings.
- #### **`add_uris`**

  (`list[str]`) –

  List of strings.
- #### **`position`**

  (`int | None`, default: `None` ) –

  Used to specify where URIs are inserted in the existing waiting URI list. `position` is 0-based. When position is omitted, URIs are appended to the back of the list. This method first executes the removal and then the addition. `position` is the position after URIs are removed, not the position when this method is called.

A download can contain multiple files and URIs are attached to each file. When removing an URI, if the same URIs exist in download, only one of them is removed for each URI in `del_uris`. In other words, if there are three URIs [http://example.org/aria2](<http://example.org/aria2>) and you want remove them all, you have to specify (at least) 3 [http://example.org/aria2](<http://example.org/aria2>) in `del_uris`.

Returns:

- `list[int]` –

  A list which contains two integers.
- `list[int]` –

  The first integer is the number of URIs deleted.
- `list[int]` –

  The second integer is the number of URIs added.

Examples:

**Original JSON-RPC Example**

The following examples add the URI [http://example.org/file](<http://example.org/file>) to the file whose index is 1 and belongs to the download GID\#0000000000000001.

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps({'jsonrpc':'2.0', 'id':'qwer',
...                       'method':'aria2.changeUri',
...                       'params':['0000000000000001', 1, [],
                                   ['http://example.org/file']]})
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer', u'jsonrpc': u'2.0', u'result': [0, 1]}
```

### force\_pause

```
force_pause(gid: str) -> str
```

Force pause a download.

This method pauses the download denoted by gid. This method behaves just like [`pause()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.pause> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">pause</span>") except that this method pauses downloads without performing any actions which take time, such as contacting BitTorrent trackers to unregister the download first.

Original signature:

```
aria2.forcePause([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to force pause.

Returns:

- `str` –

  The GID of the paused download.

### force\_pause\_all

```
force_pause_all() -> str
```

Force pause all active/waiting downloads.

This method is equal to calling [`force_pause()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.force_pause> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">force_pause</span>") for every active/waiting download.

Original signature:

```
aria2.forcePauseAll([secret])
```

Returns:

- `str` –

  `"OK"`.

### force\_remove

```
force_remove(gid: str) -> str
```

Force remove a download.

This method removes the download denoted by gid. This method behaves just like [`remove()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.remove> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">remove</span>") except that this method removes the download without performing any actions which take time, such as contacting BitTorrent trackers to unregister the download first.

Original signature:

```
aria2.forceRemove([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to force remove.

Returns:

- `str` –

  The GID of the removed download.

### force\_shutdown

```
force_shutdown() -> str
```

Force shutdown aria2.

This method shuts down aria2. This method behaves like [`shutdown()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.shutdown> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">shutdown</span>") without performing any actions which take time, such as contacting BitTorrent trackers to unregister downloads first.

Original signature:

```
aria2.forceShutdown([secret])
```

Returns:

- `str` –

  `"OK"`.

### get\_files

```
get_files(gid: str) -> dict
```

Return file list of a download.

This method returns the file list of the download denoted by gid (string). The response is an array of structs which contain following keys. Values are strings.

- `index`: Index of the file, starting at 1, in the same order as files appear in the multi-file torrent.
- `path`: File path.
- `length`: File size in bytes.
- `completedLength`: Completed length of this file in bytes. Please note that it is possible that sum of `completedLength` is less than the `completedLength` returned by the [`tell_status()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.tell_status> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">tell_status</span>") method. This is because `completedLength` in [`get_files()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.get_files> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">get_files</span>") only includes completed pieces. On the other hand, `completedLength` in [`tell_status()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.tell_status> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">tell_status</span>") also includes partially completed pieces.
- `selected`: true if this file is selected by [`--select-file`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.select_file> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">select_file</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option. If [`--select-file`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.select_file> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">select_file</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") is not specified or this is single-file torrent or not a torrent download at all, this value is always true. Otherwise false.
- `uris` Returns a list of URIs for this file. The element type is the same struct used in the [`get_uris()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.get_uris> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">get_uris</span>") method.

Original signature:

```
aria2.getFiles([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to list files of.

Returns:

- `dict` –

  The file list of a download.

Examples:

**Original JSON-RPC Example**

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.getFiles",
...         "params": ["0000000000000001"],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': [{u'index': u'1',
              u'length': u'34896138',
              u'completedLength': u'34896138',
              u'path': u'/downloads/file',
              u'selected': u'true',
              u'uris': [{u'status': u'used',
                         u'uri': u'http://example.org/file'}]}]}
```

### get\_global\_option

```
get_global_option() -> dict
```

Return the global options.

Note that this method does not return options which have no default value and have not been set on the command-line, in configuration files or RPC methods. Because global options are used as a template for the options of newly added downloads, the response contains keys returned by the [`get_option()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.get_option> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">get_option</span>") method.

Original signature:

```
aria2.getGlobalOption([secret])
```

Returns:

- `dict` –

  The global options. The response is a struct. Its keys are the names of options.
- `dict` –

  Values are strings.

### get\_global\_stat

```
get_global_stat() -> dict
```

Return global statistics such as the overall download and upload speeds.

Original signature:

```
aria2.getGlobalStat([secret])
```

Returns:

- `dict` –

  A struct that contains the following keys (values are strings):
- `dict` –

  - `downloadSpeed`: Overall download speed (byte/sec).
- `dict` –

  - `uploadSpeed`: Overall upload speed(byte/sec).
- `dict` –

  - `numActive`: The number of active downloads.
- `dict` –

  - `numWaiting`: The number of waiting downloads.
- `dict` –

  - `numStopped`: The number of stopped downloads in the current session. This value is capped by the [`--max-download-result`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.max_download_result> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">max_download_result</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option.
- `dict` –

  - `numStoppedTotal`: The number of stopped downloads in the current session and not capped by the [`--max-download-result`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.max_download_result> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">max_download_result</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option.

Examples:

**Original JSON-RPC Example**

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {"jsonrpc": "2.0", "id": "qwer", "method": "aria2.getGlobalStat"}
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': {u'downloadSpeed': u'21846',
             u'numActive': u'2',
             u'numStopped': u'0',
             u'numWaiting': u'0',
             u'uploadSpeed': u'0'}}
```

### get\_option

```
get_option(gid: str) -> dict
```

Return options of a download.

Original signature:

```
aria2.getOption([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to get the options of.

Returns:

- `dict` –

  A struct where keys are the names of options. The values are strings.
- `dict` –

  Note that this method does not return options which have
- `dict` –

  no default value and have not been set on the command-line, in configuration files or RPC methods.

Examples:

**Original JSON-RPC Example**

The following examples get options of the download GID\#0000000000000001.

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.getOption",
...         "params": ["0000000000000001"],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': {u'allow-overwrite': u'false',
             u'allow-piece-length-change': u'false',
             u'always-resume': u'true',
             u'async-dns': u'true',
 ...
```

### get\_params

```
get_params(*args: Any) -> list
```

Build the list of parameters.

This method simply removes the `None` values from the given arguments.

Parameters:

- #### **`*args`**

  (`Any`, default: `()` ) –

  List of parameters.

Returns:

- `list` –

  A new list, with `None` values filtered out.

### get\_payload

```
get_payload(
    method: str,
    params: list[Any] | None = None,
    msg_id: int | str | None = None,
    as_json: bool = True,
) -> str | dict
```

Build a payload.

Parameters:

- #### **`method`**

  (`str`) –

  The method name. You can use the constant defined in [`Client`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Client</span>").
- #### **`params`**

  (`list[Any] | None`, default: `None` ) –

  The list of parameters.
- #### **`msg_id`**

  (`int | str | None`, default: `None` ) –

  The ID of the call, sent back with the server's answer.
- #### **`as_json`**

  (`bool`, default: `True` ) –

  Whether to return the payload as a JSON-string or Python dictionary.

Returns:

- `str | dict` –

  The payload as a JSON string or as Python dictionary.

### get\_peers

```
get_peers(gid: str) -> dict
```

Return peers list of a download.

This method returns the list of peers of the download denoted by gid (string). This method is for BitTorrent only. The response is an array of structs and contains the following keys. Values are strings.

- `peerId`: Percent-encoded peer ID.
- `ip`: IP address of the peer.
- `port`: Port number of the peer.
- `bitfield`: Hexadecimal representation of the download progress of the peer. The highest bit corresponds to the piece at index 0. Set bits indicate the piece is available and unset bits indicate the piece is missing. Any spare bits at the end are set to zero.
- `amChoking`: true if aria2 is choking the peer. Otherwise false.
- `peerChoking`: true if the peer is choking aria2. Otherwise false.
- `downloadSpeed`: Download speed (byte/sec) that this client obtains from the peer.
- `uploadSpeed`: Upload speed(byte/sec) that this client uploads to the peer.
- `seeder`: true if this peer is a seeder. Otherwise false.

Original signature:

```
aria2.getPeers([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to get peers from.

Returns:

- `dict` –

  The peers connected to a download.

Examples:

**Original JSON-RPC Example**

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.getPeers",
...         "params": ["0000000000000001"],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': [{u'amChoking': u'true',
              u'bitfield': u'ffffffffffffffffffffffffffffffffffffffff',
              u'downloadSpeed': u'10602',
              u'ip': u'10.0.0.9',
              u'peerChoking': u'false',
              u'peerId': u'aria2%2F1%2E10%2E5%2D%87%2A%EDz%2F%F7%E6',
              u'port': u'6881',
              u'seeder': u'true',
              u'uploadSpeed': u'0'},
             {u'amChoking': u'false',
              u'bitfield': u'ffffeff0fffffffbfffffff9fffffcfff7f4ffff',
              u'downloadSpeed': u'8654',
              u'ip': u'10.0.0.30',
              u'peerChoking': u'false',
              u'peerId': u'bittorrent client758',
              u'port': u'37842',
              u'seeder': u'false',
              u'uploadSpeed': u'6890'}]}
```

### get\_servers

```
get_servers(gid: str) -> dict
```

Return servers currently connected for a download.

This method returns currently connected HTTP(S)/FTP/SFTP servers of the download denoted by gid (string). The response is an array of structs and contains the following keys. Values are strings.

- `index`: Index of the file, starting at 1, in the same order as files appear in the multi-file metalink.
- `servers`: A list of structs which contain the following keys.

  - `uri`: Original URI.
  - `currentUri`: This is the URI currently used for downloading. If redirection is involved, currentUri and uri may differ.
  - `downloadSpeed`: Download speed (byte/sec).

Original signature:

```
aria2.getServers([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to get servers from.

Returns:

- `dict` –

  The servers connected to a download.

Examples:

**Original JSON-RPC Example**

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.getServers",
...         "params": ["0000000000000001"],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': [{u'index': u'1',
              u'servers': [{u'currentUri': u'http://example.org/file',
                            u'downloadSpeed': u'10467',
                            u'uri': u'http://example.org/file'}]}]}
```

### get\_session\_info

```
get_session_info() -> dict
```

Return session information.

Returns:

- `dict` –

  A struct that contains the `sessionId` key, which is generated each time aria2 is invoked.

Original signature:

```
aria2.getSessionInfo([secret])
```

Examples:

**Original JSON-RPC Example**

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {"jsonrpc": "2.0", "id": "qwer", "method": "aria2.getSessionInfo"}
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': {u'sessionId': u'cd6a3bc6a1de28eb5bfa181e5f6b916d44af31a9'}}
```

### get\_uris

```
get_uris(gid: str) -> dict
```

Return URIs used in a download.

This method returns the URIs used in the download denoted by gid (string). The response is an array of structs and it contains following keys. Values are string.

- `uri`: URI
- `status`: 'used' if the URI is in use. 'waiting' if the URI is still waiting in the queue.

Original signature:

```
aria2.getUris([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to list URIs of.

Returns:

- `dict` –

  The URIs used in a download.

Examples:

**Original JSON-RPC Example**

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.getUris",
...         "params": ["0000000000000001"],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': [{u'status': u'used',
              u'uri': u'http://example.org/file'}]}
```

### get\_version

```
get_version() -> dict
```

Return aria2 version and the list of enabled features.

Original signature:

```
aria2.getVersion([secret])
```

Returns:

- `dict` –

  A struct that contains the following keys:
- `dict` –

  - `version`: Version number of aria2 as a string.
- `dict` –

  - `enabledFeatures`: List of enabled features. Each feature is given as a string.

Examples:

**Original JSON-RPC Example**

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {"jsonrpc": "2.0", "id": "qwer", "method": "aria2.getVersion"}
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': {u'enabledFeatures': [u'Async DNS',
                                  u'BitTorrent',
                                  u'Firefox3 Cookie',
                                  u'GZip',
                                  u'HTTPS',
                                  u'Message Digest',
                                  u'Metalink',
                                  u'XML-RPC'],
             u'version': u'1.11.0'}}
```

### list\_methods

```
list_methods() -> list[str]
```

Return the available RPC methods.

This method returns all the available RPC methods in an array of string. Unlike other methods, this method does not require secret token. This is safe because this method just returns the available method names.

Original signature:

```
system.listMethods()
```

Returns:

- `list[str]` –

  The list of available RPC methods.

Examples:

**Original JSON-RPC Example**

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {"jsonrpc": "2.0", "id": "qwer", "method": "system.listMethods"}
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': [u'aria2.addUri',
             u'aria2.addTorrent',
 ...
```

### list\_notifications

```
list_notifications() -> list[str]
```

Return all the available RPC notifications.

This method returns all the available RPC notifications in an array of string. Unlike other methods, this method does not require secret token. This is safe because this method just returns the available notifications names.

Original signature:

```
system.listNotifications()
```

Returns:

- `list[str]` –

  The list of available RPC notifications.

Examples:

**Original JSON-RPC Example**

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {"jsonrpc": "2.0", "id": "qwer", "method": "system.listNotifications"}
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': [u'aria2.onDownloadStart',
             u'aria2.onDownloadPause',
 ...
```

### listen\_to\_notifications

```
listen_to_notifications(
    on_download_start: Callable | None = None,
    on_download_pause: Callable | None = None,
    on_download_stop: Callable | None = None,
    on_download_complete: Callable | None = None,
    on_download_error: Callable | None = None,
    on_bt_download_complete: Callable | None = None,
    timeout: int = 5,
    handle_signals: bool = True,
) -> None
```

Start listening to aria2 notifications via WebSocket.

This method opens a WebSocket connection to the server and wait for notifications (or events) to be received. It accepts callbacks as arguments, which are functions accepting one parameter called "gid", for each type of notification.

Stop listening to notifications with the [`stop_listening`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.stop_listening> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">stop_listening</span>") method.

Parameters:

- #### **`on_download_start`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onDownloadStart` event.
- #### **`on_download_pause`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onDownloadPause` event.
- #### **`on_download_stop`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onDownloadStop` event.
- #### **`on_download_complete`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onDownloadComplete` event.
- #### **`on_download_error`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onDownloadError` event.
- #### **`on_bt_download_complete`**

  (`Callable | None`, default: `None` ) –

  Callback for the `onBtDownloadComplete` event.
- #### **`timeout`**

  (`int`, default: `5` ) –

  Timeout when waiting for data to be received. Use a small value for faster reactivity when stopping to listen. Default is 5 seconds.
- #### **`handle_signals`**

  (`bool`, default: `True` ) –

  Whether to add signal handlers to gracefully stop the loop on SIGTERM and SIGINT.

### move\_download

```
move_download(gid: str, directory: str | Path) -> str
```

Move an unfinished download through aria2-next's native RPC.

aria2-next 3.1 or later provides this method. It pauses active downloads, moves their files and resume state, and restores their previous state. Call this method alone: it cannot run inside `system.multicall`. aria2 reports a method-not-found error.

Parameters:

- #### **`gid`**

  (`str`) –

  The download GID.
- #### **`directory`**

  (`str | Path`) –

  The destination directory on the daemon's filesystem.

Returns:

- `str` –

  `OK` after the move completes.

### multicall

```
multicall(methods: list[dict]) -> list[CallReturnType]
```

Call multiple methods in a single request.

This methods encapsulates multiple method calls in a single request.

Original signature:

```
system.multicall(methods)
```

Parameters:

- #### **`methods`**

  (`list[dict]`) –

  An array of structs. The structs contain two keys: `methodName` and `params`. - `methodName` is the method name to call and - `params` is array containing parameters to the method call.

Returns:

- `list[CallReturnType]` –

  An array of responses.
- `list[CallReturnType]` –

  The elements will be either a one-item array containing the return value of the method call or a struct of fault
- `list[CallReturnType]` –

  element if an encapsulated method call fails.

Examples:

**Original JSON-RPC Example**

In the following examples, we add 2 downloads. The first one is [http://example.org/file](<http://example.org/file>) and the second one is file.torrent.

```
>>> import urllib2, json, base64
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "system.multicall",
...         "params": [
...             [
...                 {
...                     "methodName": "aria2.addUri",
...                     "params": [["http://example.org"]],
...                 },
...                 {
...                     "methodName": "aria2.addTorrent",
...                     "params": [base64.b64encode(open("file.torrent").read())],
...                 },
...             ]
...         ],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer', u'jsonrpc': u'2.0', u'result': [[u'0000000000000001'], [u'd2703803b52216d1']]}
```

JSON-RPC additionally supports Batch requests as described in the JSON-RPC 2.0 Specification:

```
>>> jsonreq = json.dumps(
...     [
...         {
...             "jsonrpc": "2.0",
...             "id": "qwer",
...             "method": "aria2.addUri",
...             "params": [["http://example.org"]],
...         },
...         {
...             "jsonrpc": "2.0",
...             "id": "asdf",
...             "method": "aria2.addTorrent",
...             "params": [base64.b64encode(open("file.torrent").read())],
...         },
...     ]
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
[{u'id': u'qwer', u'jsonrpc': u'2.0', u'result': u'0000000000000001'},
 {u'id': u'asdf', u'jsonrpc': u'2.0', u'result': u'd2703803b52216d1'}]
```

### multicall2

```
multicall2(
    calls: Multicalls2Type, insert_secret: bool = True
) -> CallReturnType
```

Call multiple methods in one request.

A method equivalent to multicall, but with a simplified usage.

Instead of providing dictionaries with "methodName" and "params" keys and values, this method allows you to provide the values only, in tuples of length 2.

With a classic multicall, you would write your params like:

```
[
    {"methodName": client.REMOVE, "params": ["0000000000000001"]},
    {"methodName": client.REMOVE, "params": ["2fa07b6e85c40205"]},
]
```

With multicall2, you can reduce the verbosity:

```
[
    (client.REMOVE, ["0000000000000001"]),
    (client.REMOVE, ["2fa07b6e85c40205"]),
]
```

> [!NOTE]
>
> multicall2 is not part of the JSON-RPC protocol specification. It is implemented here as a simple convenience method.

Parameters:

- #### **`calls`**

  (`Multicalls2Type`) –

  List of tuples composed of method name and parameters.
- #### **`insert_secret`**

  (`bool`, default: `True` ) –

  Whether to insert the secret token in the parameters or not.

Returns:

- `CallReturnType` –

  The answer from the server, as a Python object (dict / list / str / int).

### pause

```
pause(gid: str) -> str
```

Pause a download.

This method pauses the download denoted by gid (string). The status of paused download becomes paused. If the download was active, the download is placed in the front of waiting queue. While the status is paused, the download is not started. To change status to waiting, use the [`unpause()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.unpause> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">unpause</span>") method.

Original signature:

```
aria2.pause([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to pause.

Returns:

- `str` –

  The GID of the paused download.

### pause\_all

```
pause_all() -> str
```

Pause all active/waiting downloads.

This method is equal to calling [`pause()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.pause> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">pause</span>") for every active/waiting download.

Original signature:

```
aria2.pauseAll([secret])
```

Returns:

- `str` –

  `"OK"`.

### post

```
post(payload: str) -> dict
```

Send a POST request to the server.

The response is a JSON string, which we then load as a Python object.

Parameters:

- #### **`payload`**

  (`str`) –

  The payload / data to send to the remote process. It contains the following key-value pairs: "jsonrpc": "2.0", "method": method, "id": id, "params": params (optional).

Returns:

- `dict` –

  The answer from the server, as a Python dictionary.

### purge\_download\_result

```
purge_download_result() -> str
```

Purge completed/error/removed downloads from memory.

Original signature:

```
aria2.purgeDownloadResult([secret])
```

Returns:

- `str` –

  `"OK"`.

### remove

```
remove(gid: str) -> str
```

Remove a download.

This method removes the download denoted by gid (string). If the specified download is in progress, it is first stopped. The status of the removed download becomes removed. This method returns GID of removed download.

Original signature:

```
aria2.remove([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to remove.

Returns:

- `str` –

  The GID of the removed download.

Examples:

**Original JSON-RPC Example**

The following examples remove a download with GID\#0000000000000001.

```
>>> import urllib2, json
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.remove",
...         "params": ["0000000000000001"],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> c.read()
'{"id":"qwer","jsonrpc":"2.0","result":"0000000000000001"}'
```

### remove\_download\_result

```
remove_download_result(gid: str) -> str
```

Remove a completed/error/removed download from memory.

Original signature:

```
aria2.removeDownloadResult([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download result to remove.

Returns:

- `str` –

  `"OK"` for success.

Examples:

**Original JSON-RPC Example**

The following examples remove the download result of the download GID\#0000000000000001.

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.removeDownloadResult",
...         "params": ["0000000000000001"],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer', u'jsonrpc': u'2.0', u'result': u'OK'}
```

### res\_or\_raise

```
res_or_raise(response: dict) -> CallReturnType
```

Return the result of the response, or raise an error with code and message.

Parameters:

- #### **`response`**

  (`dict`) –

  A response sent by the server.

Returns:

- `CallReturnType` –

  The "result" value of the response.

Raises:

- `ClientException` –

  When the response contains an error (client/server error). See the [`ClientException`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.ClientException> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">ClientException</span>") class.

### response\_as\_exception

```
response_as_exception(response: dict) -> ClientException
```

Transform the response as a [`ClientException`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.ClientException> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">ClientException</span>") instance and return it.

Parameters:

- #### **`response`**

  (`dict`) –

  A response sent by the server.

Returns:

- `ClientException` –

  An instance of the [`ClientException`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.ClientException> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">ClientException</span>") class.

### save\_session

```
save_session() -> str
```

Save the current session to a file.

This method saves the current session to a file specified by the [`--save-session`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.save_session> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">save_session</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option.

Original signature:

```
aria2.saveSession([secret])
```

Returns:

- `str` –

  `"OK"` if it succeeds.

### shutdown

```
shutdown() -> str
```

Shutdown aria2.

Original signature:

```
aria2.shutdown([secret])
```

Returns:

- `str` –

  `"OK"`.

### stop\_listening

```
stop_listening() -> None
```

Stop listening to notifications.

Although this method returns instantly, the actual listening loop can take some time to break out, depending on the timeout that was given to [`Client.listen_to_notifications`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.listen_to_notifications> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">listen_to_notifications</span>").

### tell\_active

```
tell_active(keys: list[str] | None = None) -> list[dict]
```

Return the list of active downloads.

Original signature:

```
aria2.tellActive([secret][, keys])
```

Parameters:

- #### **`keys`**

  (`list[str] | None`, default: `None` ) –

  The keys to return. Please refer to the [`tell_status()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.tell_status> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">tell_status</span>") method.

Returns:

- `list[dict]` –

  An array of the same structs as returned by the [`tell_status()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.tell_status> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">tell_status</span>") method.

### tell\_status

```
tell_status(
    gid: str, keys: list[str] | None = None
) -> dict
```

Tell status of a download.

This method returns the progress of the download denoted by gid (string). keys is an array of strings. If specified, the response contains only keys in the keys array. If keys is empty or omitted, the response contains all keys. This is useful when you just want specific keys and avoid unnecessary transfers. For example, `tell_status("0000000000000001", ["gid", "status"])` returns the gid and status keys only. The response is a struct and contains following keys. Values are strings.

- `gid`: GID of the download.
- `status`: active for currently downloading/seeding downloads. waiting for downloads in the queue; download is not started. paused for paused downloads. error for downloads that were stopped because of error. complete for stopped and completed downloads. removed for the downloads removed by user.
- `totalLength`: Total length of the download in bytes.
- `completedLength`: Completed length of the download in bytes.
- `uploadLength`: Uploaded length of the download in bytes.
- `bitfield`: Hexadecimal representation of the download progress. The highest bit corresponds to the piece at index 0. Any set bits indicate loaded pieces, while unset bits indicate not yet loaded and/or missing pieces. Any overflow bits at the end are set to zero. When the download was not started yet, this key will not be included in the response.
- `downloadSpeed`: Download speed of this download measured in bytes/sec.
- `uploadSpeed`: Upload speed of this download measured in bytes/sec.
- `infoHash`: InfoHash. BitTorrent only.
- `numSeeders`: The number of seeders aria2 has connected to. BitTorrent only.
- `seeder` true if the local endpoint is a seeder. Otherwise false. BitTorrent only.
- `pieceLength`: Piece length in bytes.
- `numPieces`: The number of pieces.
- `connections`: The number of peers/servers aria2 has connected to.
- `errorCode`: The code of the last error for this item, if any. The value is a string. The error codes are defined in the EXIT STATUS section. This value is only available for stopped/completed downloads.
- `errorMessage`: The (hopefully) human readable error message associated to errorCode.
- `followedBy`: List of GIDs which are generated as the result of this download. For example, when aria2 downloads a Metalink file, it generates downloads described in the Metalink (see the [`--follow-metalink`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.follow_metalink> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">follow_metalink</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option). This value is useful to track auto-generated downloads. If there are no such downloads, this key will not be included in the response.
- `following`: The reverse link for followedBy. A download included in followedBy has this object's GID in its following value.
- `belongsTo`: GID of a parent download. Some downloads are a part of another download. For example, if a file in a Metalink has BitTorrent resources, the downloads of ".torrent" files are parts of that parent. If this download has no parent, this key will not be included in the response.
- `dir`:Directory to save files.
- `files`: Return the list of files. The elements of this list are the same structs used in [`get_files()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.get_files> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">get_files</span>") method.
- `bittorrent`: Struct which contains information retrieved from the .torrent (file). BitTorrent only. It contains the following keys:

  - `announceList`: List of lists of announce URIs. If the torrent contains announce and no announce-list, announce is converted to the announce-list format.
  - `comment`: The comment of the torrent. comment.utf-8 is used if available.
  - `creationDate`: The creation time of the torrent. The value is an integer since the epoch, measured in seconds.
  - `mode`: File mode of the torrent. The value is either single or multi.
  - `info`: Struct which contains data from Info dictionary. It contains following keys.

    - `name`: name in info dictionary. name.utf-8 is used if available.
- `verifiedLength`: The number of verified number of bytes while the files are being hash checked. This key exists only when this download is being hash checked.
- `verifyIntegrityPending`: true if this download is waiting for the hash check in a queue. This key exists only when this download is in the queue.

Original signature:

```
aria2.tellStatus([secret], gid[, keys])
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to tell status of.
- #### **`keys`**

  (`list[str] | None`, default: `None` ) –

  The keys to return.

Returns:

- `dict` –

  The details of a download.

Examples:

**Original JSON-RPC Example**

The following example gets information about a download with GID\#0000000000000001:

```
>>> import urllib2, json
>>> from pprint import pprint
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.tellStatus",
...         "params": ["0000000000000001"],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': {u'bitfield': u'0000000000',
             u'completedLength': u'901120',
             u'connections': u'1',
             u'dir': u'/downloads',
             u'downloadSpeed': u'15158',
             u'files': [{u'index': u'1',
                         u'length': u'34896138',
                         u'completedLength': u'34896138',
                         u'path': u'/downloads/file',
                         u'selected': u'true',
                         u'uris': [{u'status': u'used',
                                    u'uri': u'http://example.org/file'}]}],
             u'gid': u'0000000000000001',
             u'numPieces': u'34',
             u'pieceLength': u'1048576',
             u'status': u'active',
             u'totalLength': u'34896138',
             u'uploadLength': u'0',
             u'uploadSpeed': u'0'}}
```

The following example gets only specific keys:

```
>>> jsonreq = json.dumps(
...     {
...         "jsonrpc": "2.0",
...         "id": "qwer",
...         "method": "aria2.tellStatus",
...         "params": [
...             "0000000000000001",
...             ["gid", "totalLength", "completedLength"],
...         ],
...     }
... )
>>> c = urllib2.urlopen("http://localhost:6800/jsonrpc", jsonreq)
>>> pprint(json.loads(c.read()))
{u'id': u'qwer',
 u'jsonrpc': u'2.0',
 u'result': {u'completedLength': u'5701632',
             u'gid': u'0000000000000001',
             u'totalLength': u'34896138'}}
```

### tell\_stopped

```
tell_stopped(
    offset: int, num: int, keys: list[str] | None = None
) -> list[dict]
```

Return the list of stopped downloads.

This method returns a list of stopped downloads. offset is an integer and specifies the offset from the least recently stopped download.

Original signature:

```
aria2.tellStopped([secret], offset, num[, keys])
```

Parameters:

- #### **`offset`**

  (`int`) –

  Same semantics as described in the [`tell_waiting()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.tell_waiting> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">tell_waiting</span>") method.
- #### **`num`**

  (`int`) –

  An integer to specify the maximum number of downloads to be returned.
- #### **`keys`**

  (`list[str] | None`, default: `None` ) –

  The keys to return. Please refer to the [`tell_status()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.tell_status> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">tell_status</span>") method.

Returns:

- `list[dict]` –

  An array of the same structs as returned by the [`tell_status()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.tell_status> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">tell_status</span>") method.

### tell\_waiting

```
tell_waiting(
    offset: int, num: int, keys: list[str] | None = None
) -> list[dict]
```

Return the list of waiting downloads.

This method returns a list of waiting downloads, including paused ones.

Original signature:

```
aria2.tellWaiting([secret], offset, num[, keys])
```

Parameters:

- #### **`offset`**

  (`int`) –

  An integer to specify the offset from the download waiting at the front. If `offset` is a positive integer, this method returns downloads in the range of \[`offset`, `offset` + `num`). `offset` can be a negative integer. `offset == -1` points last download in the waiting queue and `offset == -2` points the download before the last download, and so on. Downloads in the response are in reversed order then. For example, imagine three downloads "A","B" and "C" are waiting in this order. `tell_waiting(0, 1)` returns `["A"]`. `tell_waiting(1, 2)` returns `["B", "C"]`. `tell_waiting(-1, 2)` returns `["C", "B"]`.
- #### **`num`**

  (`int`) –

  An integer to specify the maximum number of downloads to be returned.
- #### **`keys`**

  (`list[str] | None`, default: `None` ) –

  The keys to return. Please refer to the [`tell_status()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.tell_status> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">tell_status</span>") method.

Returns:

- `list[dict]` –

  An array of the same structs as returned by [`tell_status()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.tell_status> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">tell_status</span>") method.

### unpause

```
unpause(gid: str) -> str
```

Resume a download.

This method changes the status of the download denoted by gid (string) from paused to waiting, making the download eligible to be restarted. This method returns the GID of the unpaused download.

Original signature:

```
aria2.unpause([secret], gid)
```

Parameters:

- #### **`gid`**

  (`str`) –

  The download to resume.

Returns:

- `str` –

  The GID of the resumed download.

### unpause\_all

```
unpause_all() -> str
```

Resume all downloads.

This method is equal to calling [`unpause()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.unpause> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">unpause</span>") for every active/waiting download.

Original signature:

```
aria2.unpauseAll([secret])
```

Returns:

- `str` –

  `"OK"`.

## ClientException

```
ClientException(code: int, message: str)
```

Bases: `Exception`

An exception specific to JSON-RPC errors.

Parameters:

- ### **`code`**

  (`int`) –

  The error code.
- ### **`message`**

  (`str`) –

  The error message.

Methods:

- **`__bool__`** –

  Bulk operations return booleans or client exceptions.

Attributes:

- **`code`** –

  An aria2 error code.
- **`message`** –

  An error message.

### code

```
code = code
```

An aria2 error code.

### message

```
message = message
```

An error message.

### \_\_bool\_\_

```
__bool__()
```

Bulk operations return booleans or client exceptions.

Therefore, client exceptions must behave as booleans, and return false to mean "failure".

## Download

```
Download(api: API, struct: dict)
```

Class containing all information about a download, as retrieved with the client.

Parameters:

- ### **`api`**

  (`API`) –

  The reference to an [`API`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.API> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">API</span>") instance.
- ### **`struct`**

  (`dict`) –

  A dictionary Python object returned by the JSON-RPC client.

Methods:

- **`__eq__`** –

  Downloads are equal when their GIDs are equal.
- **`completed_length_string`** –

  Return the completed length as string.
- **`copy_files`** –

  Copy downloaded files to another directory.
- **`download_speed_string`** –

  Return the download speed as string.
- **`eta_string`** –

  Return the Estimated Time of Arrival as a string.
- **`move`** –

  Move the download in the queue, relatively.
- **`move_down`** –

  Move the download down in the queue.
- **`move_files`** –

  Move downloaded files to another directory.
- **`move_to`** –

  Move the download in the queue, absolutely.
- **`move_to_bottom`** –

  Move the download to the bottom of the queue.
- **`move_to_top`** –

  Move the download to the top of the queue.
- **`move_up`** –

  Move the download up in the queue.
- **`pause`** –

  Pause the download.
- **`piece_length_string`** –

  Return the piece length as string.
- **`progress_string`** –

  Return the progress percentage as string.
- **`purge`** –

  Purge itself from the results.
- **`remove`** –

  Remove the download from the queue (even if active).
- **`resume`** –

  Resume the download.
- **`select_files`** –

  Select the files to download, replacing the previous selection.
- **`total_length_string`** –

  Return the total length as string.
- **`update`** –

  Update the internal values of the download with more recent values.
- **`update_options`** –

  Re-fetch the options from the remote.
- **`upload_length_string`** –

  Return the upload length as string.
- **`upload_speed_string`** –

  Return the upload speed as string.
- **`verified_length_string`** –

  Return the verified length as string.

Attributes:

- **`api`** –

  A reference to the aria2 API instance that handles this download object.
- **`belongs_to`** (`Download | None`) –

  Parent download.
- **`belongs_to_id`** (`str | None`) –

  GID of a parent download.
- **`bitfield`** (`str | None`) –

  Hexadecimal representation of the download progress.
- **`bittorrent`** (`BitTorrent | None`) –

  Struct which contains information retrieved from the .torrent (file).
- **`completed_length`** (`int`) –

  Completed length of the download in bytes.
- **`connections`** (`int`) –

  Return the number of peers/servers aria2 has connected to.
- **`control_file_path`** (`Path`) –

  Return the path to the aria2 control file for this download.
- **`dir`** (`Path`) –

  Directory to save files.
- **`download_speed`** (`int`) –

  Download speed of this download measured in bytes/sec.
- **`error_code`** (`str | None`) –

  Return the code of the last error for this item, if any.
- **`error_message`** (`str | None`) –

  Return the (hopefully) human readable error message associated to errorCode.
- **`eta`** (`timedelta`) –

  Return the Estimated Time of Arrival (a timedelta).
- **`files`** (`list[File]`) –

  Return the list of files.
- **`followed_by`** (`list[Download]`) –

  List of downloads generated as the result of this download.
- **`followed_by_ids`** (`list[str]`) –

  List of GIDs which are generated as the result of this download.
- **`following`** (`Download | None`) –

  Return the download this download is following.
- **`following_id`** (`str | None`) –

  Return the reverse link for followedBy.
- **`gid`** (`str`) –

  GID of the download.
- **`has_failed`** (`bool`) –

  Return True if download has errored.
- **`info_hash`** (`str | None`) –

  Return the InfoHash.
- **`is_active`** (`bool`) –

  Return True if download is active.
- **`is_complete`** (`bool`) –

  Return True if download is complete.
- **`is_metadata`** (`bool`) –

  Return True if this download is only composed of metadata, and no actual files.
- **`is_paused`** (`bool`) –

  Return True if download is paused.
- **`is_removed`** (`bool`) –

  Return True if download was removed.
- **`is_torrent`** (`bool`) –

  Return true if this download is a torrent.
- **`is_waiting`** (`bool`) –

  Return True if download is waiting.
- **`live`** (`Download`) –

  Return the same object with updated data.
- **`name`** (`str`) –

  Return the name of the download.
- **`num_pieces`** (`int`) –

  Return the number of pieces.
- **`num_seeders`** (`int`) –

  Return the number of seeders aria2 has connected to.
- **`options`** (`Options`) –

  Options specific to this download.
- **`piece_length`** (`int`) –

  Piece length in bytes.
- **`progress`** (`float`) –

  Return the progress of the download as float.
- **`root_files_paths`** (`list[Path]`) –

  Return the unique set of directories/files for this download.
- **`seeder`** (`bool`) –

  Return True if the local endpoint is a seeder, otherwise false.
- **`status`** (`str`) –

  Return the status of the download.
- **`total_length`** (`int`) –

  Total length of the download in bytes.
- **`upload_length`** (`int`) –

  Return the uploaded length of the download in bytes.
- **`upload_speed`** (`int`) –

  Upload speed of this download measured in bytes/sec.
- **`verified_length`** (`int`) –

  Return the number of verified number of bytes while the files are being hash checked.
- **`verify_integrity_pending`** (`bool | None`) –

  Return True if this download is waiting for the hash check in a queue.

### api

```
api = api
```

A reference to the aria2 API instance that handles this download object.

### belongs\_to

```
belongs_to: Download | None
```

Parent download.

Returns:

- `Download | None` –

  An instance of [`Download`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Download> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Download</span>").

### belongs\_to\_id

```
belongs_to_id: str | None
```

GID of a parent download.

Some downloads are a part of another download. For example, if a file in a Metalink has BitTorrent resources, The downloads of ".torrent" files are parts of that parent. If this download has no parent, this key will not be included in the response.

Returns:

- `str | None` –

  The GID of the parent download.

### bitfield

```
bitfield: str | None
```

Hexadecimal representation of the download progress.

The highest bit corresponds to the piece at index 0. Any set bits indicate loaded pieces, while unset bits indicate not yet loaded and/or missing pieces. Any overflow bits at the end are set to zero. When the download was not started yet, this key will not be included in the response.

Returns:

- `str | None` –

  The hexadecimal representation of the download progress.

### bittorrent

```
bittorrent: BitTorrent | None
```

Struct which contains information retrieved from the .torrent (file).

BitTorrent only.

Returns:

- `BitTorrent | None` –

  A [BitTorrent](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.BitTorrent> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">BitTorrent</span>") instance or `None`.

### completed\_length

```
completed_length: int
```

Completed length of the download in bytes.

Returns:

- `int` –

  The completed length in bytes.

### connections

```
connections: int
```

Return the number of peers/servers aria2 has connected to.

Returns:

- `int` –

  The number of connected peers/servers.

### control\_file\_path

```
control_file_path: Path
```

Return the path to the aria2 control file for this download.

This conventional path applies when `api.engine.capabilities.control_files` is true. aria2-next stores resume state separately and does not use it.

Returns:

- `Path` –

  The control file path.

### dir

```
dir: Path
```

Directory to save files.

Returns:

- `Path` –

  The directory where the files are saved.

### download\_speed

```
download_speed: int
```

Download speed of this download measured in bytes/sec.

Returns:

- `int` –

  The download speed in bytes/sec.

### error\_code

```
error_code: str | None
```

Return the code of the last error for this item, if any.

The value is a string. The error codes are defined in the EXIT STATUS section. This value is only available for stopped/completed downloads.

Returns:

- `str | None` –

  The error code.

### error\_message

```
error_message: str | None
```

Return the (hopefully) human readable error message associated to errorCode.

Returns:

- `str | None` –

  The error message.

### eta

```
eta: timedelta
```

Return the Estimated Time of Arrival (a timedelta).

Returns:

- `timedelta` –

  ETA or `timedelta.max` if unknown.

### files

```
files: list[File]
```

Return the list of files.

The elements of this list are the same structs used in aria2.getFiles() method.

Returns:

- `list[File]` –

  The files of this download.

### followed\_by

```
followed_by: list[Download]
```

List of downloads generated as the result of this download.

Returns:

- `list[Download]` –

  A list of instances of [`Download`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Download> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Download</span>").

### followed\_by\_ids

```
followed_by_ids: list[str]
```

List of GIDs which are generated as the result of this download.

For example, when aria2 downloads a Metalink file, it generates downloads described in the Metalink (see the --follow-metalink option). This value is useful to track auto-generated downloads. If there are no such downloads, this key will not be included in the response.

Returns:

- `list[str]` –

  The children downloads IDs.

### following

```
following: Download | None
```

Return the download this download is following.

Returns:

- `Download | None` –

  An instance of [`Download`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Download> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">Download</span>").

### following\_id

```
following_id: str | None
```

Return the reverse link for followedBy.

A download included in followedBy has this object's GID in its following value.

Returns:

- `str | None` –

  The parent download ID.

### gid

```
gid: str
```

GID of the download.

Returns:

- `str` –

  The download GID.

### has\_failed

```
has_failed: bool
```

Return True if download has errored.

Returns:

- `bool` –

  If this download has failed.

### info\_hash

```
info_hash: str | None
```

Return the InfoHash.

BitTorrent only.

Returns:

- `str | None` –

  The InfoHash.

### is\_active

```
is_active: bool
```

Return True if download is active.

Returns:

- `bool` –

  If this download is active.

### is\_complete

```
is_complete: bool
```

Return True if download is complete.

Returns:

- `bool` –

  If this download is complete.

### is\_metadata

```
is_metadata: bool
```

Return True if this download is only composed of metadata, and no actual files.

Returns:

- `bool` –

  If this is a metadata download.

### is\_paused

```
is_paused: bool
```

Return True if download is paused.

Returns:

- `bool` –

  If this download is paused.

### is\_removed

```
is_removed: bool
```

Return True if download was removed.

Returns:

- `bool` –

  If this download was removed.

### is\_torrent

```
is_torrent: bool
```

Return true if this download is a torrent.

Returns:

- `bool` –

  If this is a torrent downlaod.

### is\_waiting

```
is_waiting: bool
```

Return True if download is waiting.

Returns:

- `bool` –

  If this download is waiting.

### live

```
live: Download
```

Return the same object with updated data.

Returns:

- `Download` –

  Itself.

### name

```
name: str
```

Return the name of the download.

Name is the name of the file if single-file, first file's directory name if multi-file. The GID is returned while file metadata is unavailable.

Returns:

- `str` –

  The download name.

### num\_pieces

```
num_pieces: int
```

Return the number of pieces.

Returns:

- `int` –

  The number of pieces.

### num\_seeders

```
num_seeders: int
```

Return the number of seeders aria2 has connected to.

BitTorrent only.

Returns:

- `int` –

  The numbers of seeders.

### options

```
options: Options
```

Options specific to this download.

Returns:

- `Options` –

  The download options.

### piece\_length

```
piece_length: int
```

Piece length in bytes.

Returns:

- `int` –

  The piece length in bytes.

### progress

```
progress: float
```

Return the progress of the download as float.

Returns:

- `float` –

  Progress percentage.

### root\_files\_paths

```
root_files_paths: list[Path]
```

Return the unique set of directories/files for this download.

Instead of returning all the leaves like self.files, return the relative root directories if any, and relative root files.

This property is useful when we need to list the directories and files in order to move or copy them. We don't want to copy files one by one, but rather entire directories at once when possible.

Returns:

- `list[Path]` –

  The root file paths.

Examples:

Download directory is `/a/b`.

```
>>> self.files
["/a/b/c/1.txt", "/a/b/c/2.txt", "/a/b/3.txt"]
>>> self.root_files_paths
["/a/b/c", "/a/b/3.txt"]
```

### seeder

```
seeder: bool
```

Return True if the local endpoint is a seeder, otherwise false.

BitTorrent only.

Returns:

- `bool` –

  If the local endpoint is a seeder.

### status

```
status: str
```

Return the status of the download.

Returns:

- `str` –

  `active`, `waiting`, `paused`, `error`, `complete` or `removed`.

### total\_length

```
total_length: int
```

Total length of the download in bytes.

Returns:

- `int` –

  The total length in bytes.

### upload\_length

```
upload_length: int
```

Return the uploaded length of the download in bytes.

Returns:

- `int` –

  The uploaded length in bytes.

### upload\_speed

```
upload_speed: int
```

Upload speed of this download measured in bytes/sec.

Returns:

- `int` –

  The upload speed in bytes/sec.

### verified\_length

```
verified_length: int
```

Return the number of verified number of bytes while the files are being hash checked.

This key exists only when this download is being hash checked.

Returns:

- `int` –

  The verified length.

### verify\_integrity\_pending

```
verify_integrity_pending: bool | None
```

Return True if this download is waiting for the hash check in a queue.

This key exists only when this download is in the queue.

Returns:

- `bool | None` –

  Whether this download is waiting for the hash check.

### \_\_eq\_\_

```
__eq__(other: object) -> bool
```

Downloads are equal when their GIDs are equal.

### completed\_length\_string

```
completed_length_string(human_readable: bool = True) -> str
```

Return the completed length as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The completed length string.

### copy\_files

```
copy_files(
    to_directory: str | Path, force: bool = False
) -> bool
```

Copy downloaded files to another directory.

Parameters:

- #### **`to_directory`**

  (`str | Path`) –

  The target directory to copy files into.
- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to move files even if download is not complete.

Returns:

- `bool` –

  Success or failure of the operation.

### download\_speed\_string

```
download_speed_string(human_readable: bool = True) -> str
```

Return the download speed as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The download speed string.

### eta\_string

```
eta_string(precision: int = 0) -> str
```

Return the Estimated Time of Arrival as a string.

Parameters:

- #### **`precision`**

  (`int`, default: `0` ) –

  The number of time units to display. Use 0 to display all units.

Returns:

- `str` –

  The Estimated Time of Arrival as a string.

### move

```
move(pos: int) -> int
```

Move the download in the queue, relatively.

Parameters:

- #### **`pos`**

  (`int`) –

  Number of times to move.

Returns:

- `int` –

  The new position of the download.

### move\_down

```
move_down(pos: int = 1) -> int
```

Move the download down in the queue.

Parameters:

- #### **`pos`**

  (`int`, default: `1` ) –

  Number of times to move down.

Returns:

- `int` –

  The new position of the download.

### move\_files

```
move_files(
    to_directory: str | Path, force: bool = False
) -> bool
```

Move downloaded files to another directory.

With `force=True`, update aria2's output directory for unfinished downloads and move their control file too. Active downloads resume after the move; paused downloads remain paused. This requires a localhost connection.

Parameters:

- #### **`to_directory`**

  (`str | Path`) –

  The target directory to move files to.
- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to move unfinished downloads and change their output directory.

Returns:

- `bool` –

  Success or failure of the operation.

### move\_to

```
move_to(pos: int) -> int
```

Move the download in the queue, absolutely.

Parameters:

- #### **`pos`**

  (`int`) –

  The absolute position in the queue to take.

Returns:

- `int` –

  The new position of the download.

### move\_to\_bottom

```
move_to_bottom() -> int
```

Move the download to the bottom of the queue.

Returns:

- `int` –

  The new position of the download.

### move\_to\_top

```
move_to_top() -> int
```

Move the download to the top of the queue.

Returns:

- `int` –

  The new position of the download.

### move\_up

```
move_up(pos: int = 1) -> int
```

Move the download up in the queue.

Parameters:

- #### **`pos`**

  (`int`, default: `1` ) –

  Number of times to move up.

Returns:

- `int` –

  The new position of the download.

### pause

```
pause(force: bool = False) -> bool
```

Pause the download.

Parameters:

- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to force pause (don't contact servers).

Returns:

- `bool` –

  Always True (raises exception otherwise).

Raises:

- `ClientException` –

  When pausing failed.

### piece\_length\_string

```
piece_length_string(human_readable: bool = True) -> str
```

Return the piece length as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The piece length string.

### progress\_string

```
progress_string(digits: int = 2) -> str
```

Return the progress percentage as string.

Parameters:

- #### **`digits`**

  (`int`, default: `2` ) –

  Number of decimal digits to use.

Returns:

- `str` –

  The progress percentage.

### purge

```
purge() -> bool
```

Purge itself from the results.

Returns:

- `bool` –

  Success or failure of the operation.

### remove

```
remove(force: bool = False, files: bool = False) -> bool
```

Remove the download from the queue (even if active).

Parameters:

- #### **`force`**

  (`bool`, default: `False` ) –

  Whether to force removal.
- #### **`files`**

  (`bool`, default: `False` ) –

  Whether to remove files as well.

Returns:

- `bool` –

  Always True (raises exception otherwise).

Raises:

- `ClientException` –

  When removal failed.

### resume

```
resume() -> bool
```

Resume the download.

Returns:

- `bool` –

  Always True (raises exception otherwise).

Raises:

- `ClientException` –

  When resuming failed.

### select\_files

```
select_files(indexes: Sequence[int]) -> bool
```

Select the files to download, replacing the previous selection.

Use the one-based indexes from [`files`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Download.files> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">files</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>   </span>"). Torrent metadata must be available before files can be selected. aria2 may also download parts of adjacent files that share torrent pieces. An active download may restart when aria2 applies the selection.

Parameters:

- #### **`indexes`**

  (`Sequence[int]`) –

  The indexes of the files to download. Select at least one file.

Returns:

- `bool` –

  Whether aria2 accepted the selection. On success, refresh this download's data.

Raises:

- `ValueError` –

  If the selection is empty or contains an invalid file index.
- `ClientException` –

  If aria2 rejects the selection.

### total\_length\_string

```
total_length_string(human_readable: bool = True) -> str
```

Return the total length as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The total length string.

### update

```
update() -> None
```

Update the internal values of the download with more recent values.

### update\_options

```
update_options() -> None
```

Re-fetch the options from the remote.

### upload\_length\_string

```
upload_length_string(human_readable: bool = True) -> str
```

Return the upload length as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The upload length string.

### upload\_speed\_string

```
upload_speed_string(human_readable: bool = True) -> str
```

Return the upload speed as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The upload speed string.

### verified\_length\_string

```
verified_length_string(human_readable: bool = True) -> str
```

Return the verified length as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The verified length string.

## Engine

```
Engine(
    name: str,
    version: str,
    capabilities: EngineCapabilities,
)
```

Identity and capabilities of a connected aria2 or aria2-next daemon.

Attributes:

- **`capabilities`** (`EngineCapabilities`) –

  Features supported by this engine.
- **`name`** (`str`) –

  The engine product name, either `aria2` or `aria2-next`.
- **`version`** (`str`) –

  The version reported by the daemon.

### capabilities

```
capabilities: EngineCapabilities
```

Features supported by this engine.

### name

```
name: str
```

The engine product name, either `aria2` or `aria2-next`.

### version

```
version: str
```

The version reported by the daemon.

## EngineCapabilities

```
EngineCapabilities(
    ftp: bool,
    metalink3: bool,
    control_files: bool,
    move_download: bool,
)
```

Features available through the connected engine.

Attributes:

- **`control_files`** (`bool`) –

  Whether resume state uses adjacent `.aria2` files.
- **`ftp`** (`bool`) –

  Whether FTP downloads are supported.
- **`metalink3`** (`bool`) –

  Whether Metalink 3 documents are supported.
- **`move_download`** (`bool`) –

  Whether the engine provides a native RPC to move unfinished downloads.

### control\_files

```
control_files: bool
```

Whether resume state uses adjacent `.aria2` files.

### ftp

```
ftp: bool
```

Whether FTP downloads are supported.

### metalink3

```
metalink3: bool
```

Whether Metalink 3 documents are supported.

### move\_download

```
move_download: bool
```

Whether the engine provides a native RPC to move unfinished downloads.

## File

```
File(struct: dict)
```

Information about a download's file.

Parameters:

- ### **`struct`**

  (`dict`) –

  A dictionary Python object returned by the JSON-RPC client.

Methods:

- **`__eq__`** –

  Files are equal when their `path` values are equal.
- **`completed_length_string`** –

  Return the completed length as string.
- **`length_string`** –

  Return the length as string.

Attributes:

- **`completed_length`** (`int`) –

  Completed length of this file in bytes.
- **`index`** (`int`) –

  Index of the file, starting at 1, in the same order as files appear in the multi-file torrent.
- **`is_metadata`** (`bool`) –

  Return True if this file is aria2 metadata and not an actual file.
- **`length`** (`int`) –

  Return the file size in bytes.
- **`path`** (`Path`) –

  File path.
- **`selected`** (`bool`) –

  Return True if this file is selected by [`--select-file`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.select_file> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">select_file</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option.
- **`uris`** (`list[dict]`) –

  Return a list of URIs for this file.

### completed\_length

```
completed_length: int
```

Completed length of this file in bytes.

Please note that it is possible that sum of completedLength is less than the completedLength returned by the aria2.tellStatus() method. This is because completedLength in aria2.getFiles() only includes completed pieces. On the other hand, completedLength in aria2.tellStatus() also includes partially completed pieces.

Returns:

- `int` –

  The completed length.

### index

```
index: int
```

Index of the file, starting at 1, in the same order as files appear in the multi-file torrent.

Returns:

- `int` –

  The index of the file.

### is\_metadata

```
is_metadata: bool
```

Return True if this file is aria2 metadata and not an actual file.

Returns:

- `bool` –

  If the file is metadata.

### length

```
length: int
```

Return the file size in bytes.

Returns:

- `int` –

  The file size in bytes.

### path

```
path: Path
```

File path.

Returns:

- `Path` –

  The file path.

### selected

```
selected: bool
```

Return True if this file is selected by [`--select-file`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.select_file> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">select_file</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option.

If [`--select-file`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.select_file> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">select_file</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") is not specified or this is single-file torrent or not a torrent download at all, this value is always true. Otherwise false.

Returns:

- `bool` –

  If this file is selected.

### uris

```
uris: list[dict]
```

Return a list of URIs for this file.

The element type is the same struct used in the [`client.get_uris()`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Client.get_uris> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-method\"></code>            <span class=\"doc doc-object-name doc-function-name\">get_uris</span>") method.

Returns:

- `list[dict]` –

  The list of URIs.

### \_\_eq\_\_

```
__eq__(other: object) -> bool
```

Files are equal when their `path` values are equal.

### completed\_length\_string

```
completed_length_string(human_readable: bool = True) -> str
```

Return the completed length as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The completed length string.

### length\_string

```
length_string(human_readable: bool = True) -> str
```

Return the length as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The length string.

## Notification

```
Notification(event_type: str, gid: str)
```

A helper class for notifications.

You should not need to use this class. It simply provides methods to instantiate a notification with a message received from the server through a WebSocket, or to raise a ClientException if the message is invalid.

Parameters:

- ### **`event_type`**

  (`str`) –

  The notification type. Possible types are available in the NOTIFICATION\_TYPES variable.
- ### **`gid`**

  (`str`) –

  The GID of the download related to the notification.

Methods:

- **`from_message`** –

  Return an instance of Notification.
- **`get_or_raise`** –

  Raise a ClientException when the message is invalid or return a Notification instance.

Attributes:

- **`gid`** –

  The download GID.
- **`type`** –

  The event type.

### gid

```
gid = gid
```

The download GID.

### type

```
type = event_type
```

The event type.

### from\_message

```
from_message(message: dict) -> Notification
```

Return an instance of Notification.

This method expects a valid message (not containing errors).

Parameters:

- #### **`message`**

  (`dict`) –

  A valid message received over WebSocket.

Returns:

- `Notification` –

  A Notification instance.

### get\_or\_raise

```
get_or_raise(message: dict) -> Notification
```

Raise a ClientException when the message is invalid or return a Notification instance.

Parameters:

- #### **`message`**

  (`dict`) –

  The JSON-loaded message received over WebSocket.

Returns:

- `Notification` –

  A Notification instance if the message is valid.

Raises:

- `ClientException` –

  When the message contains an error.

## Options

```
Options(
    api: API, struct: dict, download: Download | None = None
)
```

This class holds information retrieved with the `get_option` or `get_global_option` methods of the client.

Instances are given a reference to an [`API`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.API> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-class\"></code>            <span class=\"doc doc-object-name doc-class-name\">API</span>") instance to be able to change their values both locally and remotely, by using the API client and calling remote methods to change options.

The options are available with the same names, using underscores instead of dashes, except for "continue" (which is a Python reserved keyword) which is here called "continue\_downloads". For example, "max-concurrent-downloads" is used like `options.max_concurrent_downloads = 5`.

Setters validate names, values, and whether the option can be changed for this scope before changing daemon state. Invalid options raise `ValueError`. Startup options can be read but cannot be changed through RPC. Download creation options such as `pause` must be passed to the API's `add_*` methods.

Path options accept strings and `pathlib.Path` objects. Their values are stored and returned as strings.

Parameters:

- ### **`api`**

  (`API`) –

  The reference to an API instance.
- ### **`struct`**

  (`dict`) –

  A dictionary Python object returned by the JSON-RPC client.
- ### **`download`**

  (`Download | None`, default: `None` ) –

  An optional download object to inform about the owner, or None to tell they are global options.

Methods:

- **`get`** –

  Get the value of an option given its name.
- **`get_struct`** –

  Return a copy of the struct dictionary of this Options object.
- **`set`** –

  Set the value of an option given its name.

Attributes:

- **`all_proxy`** (`str`) –

  Return the `all-proxy` option value.
- **`all_proxy_passwd`** (`str`) –

  Return the `all-proxy-passwd` option value.
- **`all_proxy_user`** (`str`) –

  Return the `all-proxy-user` option value.
- **`allow_overwrite`** (`bool`) –

  Return the `allow-overwrite` option value.
- **`allow_piece_length_change`** (`bool`) –

  Return the `allow-piece-length-change` option value.
- **`always_resume`** (`bool`) –

  Return the `always-resume` option value.
- **`api`** (`API`) –

  A reference to the aria2 API instance that handles these options.
- **`are_global`** (`bool`) –

  Tell if options are global, or tied to a Download object.
- **`async_dns`** (`bool`) –

  Return the `async-dns` option value.
- **`async_dns_server`** (`list[str]`) –

  Return the `async-dns-server` option value.
- **`auto_file_renaming`** (`bool`) –

  Return the `auto-file-renaming` option value.
- **`auto_save_interval`** (`int`) –

  Save a control file (\*.aria2) every SEC seconds.
- **`bt_detach_seed_only`** (`bool`) –

  Return the `bt-detach-seed-only` option value.
- **`bt_enable_hook_after_hash_check`** (`bool`) –

  Return the `bt-enable-hook-after-hash-check` option value.
- **`bt_enable_lpd`** (`bool`) –

  Return the `bt-enable-lpd` option value.
- **`bt_exclude_tracker`** (`list[str]`) –

  Return the `bt-exclude-tracker` option value.
- **`bt_external_ip`** (`str`) –

  Return the `bt-external-ip` option value.
- **`bt_force_encryption`** (`bool`) –

  Return the `bt-force-encryption` option value.
- **`bt_hash_check_seed`** (`bool`) –

  Return the `bt-hash-check-seed` option value.
- **`bt_lpd_interface`** (`str`) –

  Return the `bt-lpd-interface` option value.
- **`bt_max_open_files`** (`int`) –

  Return the `bt-max-open-files` option value.
- **`bt_max_peers`** (`int`) –

  Return the `bt-max-peers` option value.
- **`bt_metadata_only`** (`bool`) –

  Return the `bt-metadata-only` option value.
- **`bt_min_crypto_level`** (`str`) –

  Return the `bt-min-crypto-level` option value.
- **`bt_prioritize_piece`** (`str`) –

  Return the `bt-prioritize-piece` option value.
- **`bt_remove_unselected_file`** (`bool`) –

  Return the `bt-remove-unselected-file` option value.
- **`bt_request_peer_speed_limit`** (`int`) –

  Return the `bt-request-peer-speed-limit` option value.
- **`bt_require_crypto`** (`bool`) –

  Return the `bt-require-crypto` option value.
- **`bt_save_metadata`** (`bool`) –

  Return the `bt-save-metadata` option value.
- **`bt_seed_unverified`** (`bool`) –

  Return the `bt-seed-unverified` option value.
- **`bt_stop_timeout`** (`int`) –

  Return the `bt-stop-timeout` option value.
- **`bt_tracker`** (`list[str]`) –

  Return the `bt-tracker` option value.
- **`bt_tracker_connect_timeout`** (`int`) –

  Return the `bt-tracker-connect-timeout` option value.
- **`bt_tracker_interval`** (`int`) –

  Return the `bt-tracker-interval` option value.
- **`bt_tracker_timeout`** (`int`) –

  Return the `bt-tracker-timeout` option value.
- **`ca_certificate`** (`str`) –

  Return the `ca-certificate` option value.
- **`certificate`** (`str`) –

  Return the `certificate` option value.
- **`check_certificate`** (`bool`) –

  Return the `check-certificate` option value.
- **`check_integrity`** (`bool`) –

  Return the `check-integrity` option value.
- **`checksum`** (`str`) –

  Return the `checksum` option value.
- **`conditional_get`** (`bool`) –

  Return the `conditional-get` option value.
- **`conf_path`** (`str`) –

  Return the `conf-path` option value.
- **`connect_timeout`** (`int`) –

  Return the `connect-timeout` option value.
- **`console_log_level`** (`str`) –

  Return the `console-log-level` option value.
- **`continue_downloads`** (`bool`) –

  Return the `continue-downloads` option value.
- **`daemon`** (`bool`) –

  Return the `daemon` option value.
- **`deferred_input`** (`bool`) –

  Return the `deferred-input` option value.
- **`dht_entry_point`** (`str`) –

  Return the `dht-entry-point` option value.
- **`dht_entry_point6`** (`str`) –

  Return the `dht-entry-point6` option value.
- **`dht_file_path`** (`str`) –

  Return the `dht-file-path` option value.
- **`dht_file_path6`** (`str`) –

  Return the `dht-file-path6` option value.
- **`dht_listen_addr6`** (`str`) –

  Return the `dht-listen-addr6` option value.
- **`dht_listen_port`** (`str`) –

  Return the `dht-listen-port` option value.
- **`dht_message_timeout`** (`int`) –

  Return the `dht-message-timeout` option value.
- **`dir`** (`str`) –

  Return the `dir` option value.
- **`disable_ipv6`** (`bool`) –

  Return the `disable-ipv6` option value.
- **`disk_cache`** (`int`) –

  Return the `disk-cache` option value.
- **`download`** (`Download | None`) –

  A reference to the download object for which these options apply.
- **`download_result`** (`str`) –

  Return the `download-result` option value.
- **`dry_run`** (`bool`) –

  Return the `dry-run` option value.
- **`dscp`** (`str`) –

  Return the `dscp` option value.
- **`enable_color`** (`bool`) –

  Return the `enable-color` option value.
- **`enable_dht`** (`bool`) –

  Return the `enable-dht` option value.
- **`enable_dht6`** (`bool`) –

  Return the `enable-dht6` option value.
- **`enable_http_keep_alive`** (`bool`) –

  Return the `enable-http-keep-alive` option value.
- **`enable_http_pipelining`** (`bool`) –

  Return the `enable-http-pipelining` option value.
- **`enable_mmap`** (`bool`) –

  Return the `enable-mmap` option value.
- **`enable_peer_exchange`** (`bool`) –

  Return the `enable-peer-exchange` option value.
- **`enable_rpc`** (`bool`) –

  Return the `enable-rpc` option value.
- **`event_poll`** (`str`) –

  Specify the method for polling events.
- **`file_allocation`** (`str`) –

  Return the `file-allocation` option value.
- **`follow_metalink`** (`str`) –

  Return the `follow-metalink` option value.
- **`follow_torrent`** (`str`) –

  Return the `follow-torrent` option value.
- **`force_save`** (`bool`) –

  Return the `force-save` option value.
- **`force_sequential`** (`bool`) –

  Return the `force-sequential` option value.
- **`ftp_passwd`** (`str`) –

  Return the `ftp-passwd` option value.
- **`ftp_pasv`** (`bool`) –

  Return the `ftp-pasv` option value.
- **`ftp_proxy`** (`str`) –

  Return the `ftp-proxy` option value.
- **`ftp_proxy_passwd`** (`str`) –

  Return the `ftp-proxy-passwd` option value.
- **`ftp_proxy_user`** (`str`) –

  Return the `ftp-proxy-user` option value.
- **`ftp_reuse_connection`** (`bool`) –

  Return the `ftp-reuse-connection` option value.
- **`ftp_type`** (`str`) –

  Return the `ftp-type` option value.
- **`ftp_user`** (`str`) –

  Return the `ftp-user` option value.
- **`gid`** (`str`) –

  Return the `gid` option value.
- **`hash_check_only`** (`bool`) –

  Return the `hash-check-only` option value.
- **`header`** (`str | list[str]`) –

  Return the `header` option value.
- **`http_accept_gzip`** (`bool`) –

  Return the `http-accept-gzip` option value.
- **`http_auth_challenge`** (`bool`) –

  Return the `http-auth-challenge` option value.
- **`http_no_cache`** (`bool`) –

  Return the `http-no-cache` option value.
- **`http_passwd`** (`str`) –

  Return the `http-passwd` option value.
- **`http_proxy`** (`str`) –

  Return the `http-proxy` option value.
- **`http_proxy_passwd`** (`str`) –

  Return the `http-proxy-passwd` option value.
- **`http_proxy_user`** (`str`) –

  Return the `http-proxy-user` option value.
- **`http_user`** (`str`) –

  Return the `http-user` option value.
- **`https_proxy`** (`str`) –

  Return the `https-proxy` option value.
- **`https_proxy_passwd`** (`str`) –

  Return the `https-proxy-passwd` option value.
- **`https_proxy_user`** (`str`) –

  Return the `https-proxy-user` option value.
- **`human_readable`** (`bool`) –

  Return the `human-readable` option value.
- **`index_out`** (`str | list[str]`) –

  Return the `index-out` option value.
- **`input_file`** (`str`) –

  Return the `input-file` option value.
- **`interface`** (`str`) –

  Return the `interface` option value.
- **`keep_unfinished_download_result`** (`bool`) –

  Return the `keep-unfinished-download-result` option value.
- **`listen_port`** (`str`) –

  Return the `listen-port` option value.
- **`load_cookies`** (`str`) –

  Return the `load-cookies` option value.
- **`log`** (`str`) –

  Return the `log` option value.
- **`log_level`** (`str`) –

  Return the `log-level` option value.
- **`lowest_speed_limit`** (`int`) –

  Return the `lowest-speed-limit` option value.
- **`max_concurrent_downloads`** (`int`) –

  Return the `max-concurrent-downloads` option value.
- **`max_connection_per_server`** (`int`) –

  Return the `max-connection-per-server` option value.
- **`max_download_limit`** (`int`) –

  Return the `max-download-limit` option value.
- **`max_download_result`** (`int`) –

  Return the `max-download-result` option value.
- **`max_file_not_found`** (`int`) –

  Return the `max-file-not-found` option value.
- **`max_mmap_limit`** (`int`) –

  Return the `max-mmap-limit` option value.
- **`max_overall_download_limit`** (`int`) –

  Return the `max-overall-download-limit` option value.
- **`max_overall_upload_limit`** (`int`) –

  Return the `max-overall-upload-limit` option value.
- **`max_resume_failure_tries`** (`int`) –

  Return the `max-resume-failure-tries` option value.
- **`max_tries`** (`int`) –

  Return the `max-tries` option value.
- **`max_upload_limit`** (`int`) –

  Return the `max-upload-limit` option value.
- **`metalink_base_uri`** (`str`) –

  Return the `metalink-base-uri` option value.
- **`metalink_enable_unique_protocol`** (`bool`) –

  Return the `metalink-enable-unique-protocol` option value.
- **`metalink_file`** (`str`) –

  Return the `metalink-file` option value.
- **`metalink_language`** (`str`) –

  Return the `metalink-language` option value.
- **`metalink_location`** (`list[str]`) –

  Return the `metalink-location` option value.
- **`metalink_os`** (`str`) –

  Return the `metalink-os` option value.
- **`metalink_preferred_protocol`** (`str`) –

  Return the `metalink-preferred-protocol` option value.
- **`metalink_version`** (`str`) –

  Return the `metalink-version` option value.
- **`min_split_size`** (`int`) –

  Return the `min-split-size` option value.
- **`min_tls_version`** (`str`) –

  Return the `min-tls-version` option value.
- **`multiple_interface`** (`list[str]`) –

  Return the `multiple-interface` option value.
- **`netrc_path`** (`str`) –

  Return the `netrc-path` option value.
- **`no_conf`** (`bool`) –

  Return the `no-conf` option value.
- **`no_file_allocation_limit`** (`int`) –

  Return the `no-file-allocation-limit` option value.
- **`no_netrc`** (`bool`) –

  Return the `no-netrc` option value.
- **`no_proxy`** (`str`) –

  Return the `no-proxy` option value.
- **`on_bt_download_complete`** (`str`) –

  Return the `on-bt-download-complete` option value.
- **`on_download_complete`** (`str`) –

  Return the `on-download-complete` option value.
- **`on_download_error`** (`str`) –

  Return the `on-download-error` option value.
- **`on_download_pause`** (`str`) –

  Return the `on-download-pause` option value.
- **`on_download_start`** (`str`) –

  Return the `on-download-start` option value.
- **`on_download_stop`** (`str`) –

  Return the `on-download-stop` option value.
- **`optimize_concurrent_downloads`** (`str`) –

  Return the `optimize-concurrent-downloads` option value.
- **`out`** (`str`) –

  Return the `out` option value.
- **`parameterized_uri`** (`bool`) –

  Return the `parameterized-uri` option value.
- **`pause`** (`bool`) –

  Return the `pause` option value.
- **`pause_metadata`** (`bool`) –

  Return the `pause-metadata` option value.
- **`peer_id_prefix`** (`str`) –

  Return the `peer-id-prefix` option value.
- **`piece_length`** (`str`) –

  Return the `piece-length` option value.
- **`private_key`** (`str`) –

  Return the `private-key` option value.
- **`proxy_method`** (`str`) –

  Return the `proxy-method` option value.
- **`quiet`** (`bool`) –

  Return the `quiet` option value.
- **`realtime_chunk_checksum`** (`bool`) –

  Return the `realtime-chunk-checksum` option value.
- **`referer`** (`str`) –

  Return the `referer` option value.
- **`remote_time`** (`bool`) –

  Return the `remote-time` option value.
- **`remove_control_file`** (`bool`) –

  Return the `remove-control-file` option value.
- **`retry_wait`** (`int`) –

  Return the `retry-wait` option value.
- **`reuse_uri`** (`bool`) –

  Return the `reuse-uri` option value.
- **`rlimit_nofile`** (`int`) –

  Return the `rlimit-nofile` option value.
- **`rpc_allow_origin_all`** (`bool`) –

  Return the `rpc-allow-origin-all` option value.
- **`rpc_certificate`** (`str`) –

  Return the `rpc-certificate` option value.
- **`rpc_listen_all`** (`bool`) –

  Return the `rpc-listen-all` option value.
- **`rpc_listen_port`** (`int`) –

  Return the `rpc-listen-port` option value.
- **`rpc_max_request_size`** (`str`) –

  Return the `rpc-max-request-size` option value.
- **`rpc_passwd`** (`str`) –

  Return the `rpc-passwd` option value.
- **`rpc_private_key`** (`str`) –

  Return the `rpc-private-key` option value.
- **`rpc_save_upload_metadata`** (`bool`) –

  Return the `rpc-save-upload-metadata` option value.
- **`rpc_secret`** (`str`) –

  Return the `rpc-secret` option value.
- **`rpc_secure`** (`bool`) –

  Return the `rpc-secure` option value.
- **`rpc_user`** (`str`) –

  Return the `rpc-user` option value.
- **`save_cookies`** (`str`) –

  Return the `save-cookies` option value.
- **`save_not_found`** (`bool`) –

  Return the `save-not-found` option value.
- **`save_session`** (`str`) –

  Return the `save-session` option value.
- **`save_session_interval`** (`int`) –

  Return the `save-session-interval` option value.
- **`seed_ratio`** (`float`) –

  Return the `seed-ratio` option value.
- **`seed_time`** (`float`) –

  Return the `seed-time` option value.
- **`select_file`** (`str`) –

  Return the `select-file` option value.
- **`server_stat_if`** (`str`) –

  Return the `server-stat-if` option value.
- **`server_stat_of`** (`str`) –

  Return the `server-stat-of` option value.
- **`server_stat_timeout`** (`int`) –

  Return the `server-stat-timeout` option value.
- **`show_console_readout`** (`bool`) –

  Return the `show-console-readout` option value.
- **`show_files`** (`bool`) –

  Return the `show-files` option value.
- **`socket_recv_buffer_size`** (`int`) –

  Return the `socket-recv-buffer-size` option value.
- **`split`** (`int`) –

  Return the `split` option value.
- **`ssh_host_key_md`** (`str`) –

  Return the `ssh-host-key-md` option value.
- **`stderr`** (`bool`) –

  Return the `stderr` option value.
- **`stop`** (`int`) –

  Return the `stop` option value.
- **`stop_with_process`** (`int`) –

  Return the `stop-with-process` option value.
- **`stream_piece_selector`** (`str`) –

  Return the `stream-piece-selector` option value.
- **`summary_interval`** (`int`) –

  Return the `summary-interval` option value.
- **`timeout`** (`int`) –

  Return the `timeout` option value.
- **`torrent_file`** (`str`) –

  Return the `torrent-file` option value.
- **`truncate_console_readout`** (`bool`) –

  Return the `truncate-console-readout` option value.
- **`uri_selector`** (`str`) –

  Return the `uri-selector` option value.
- **`use_head`** (`bool`) –

  Return the `use-head` option value.
- **`user_agent`** (`str`) –

  Return the `user-agent` option value.

### all\_proxy

```
all_proxy: str
```

Return the `all-proxy` option value.

Use a proxy server for all protocols.

To override a previously defined proxy, use "". You also can override this setting and specify a proxy server for a particular protocol using --http-proxy, --https-proxy and --ftp-proxy options. This affects all downloads. The format of PROXY is `[http://][USER:PASSWORD@]HOST[:PORT]`. See also ENVIRONMENT section.

> [!NOTE]
>
> If user and password are embedded in proxy URI and they are also specified by --{http,https,ftp, all}-proxy-{user,passwd} options, those specified later override prior options. For example, if you specified http-proxy-user=myname, http-proxy-passwd=mypass in aria2.conf and you specified --http-proxy="[http://proxy](<http://proxy>)" on the command-line, then you'd get HTTP proxy [http://proxy](<http://proxy>) with user myname and password mypass.
>
> Another example: if you specified on the command-line --http-proxy="[http://user:pass@proxy](<http://user:pass@proxy>)" --http-proxy-user="myname" --http-proxy-passwd="mypass", then you'd get HTTP proxy [http://proxy](<http://proxy>) with user myname and password mypass.
>
> One more example: if you specified in command-line --http-proxy-user="myname" --http-proxy-passwd="mypass" --http-proxy="[http://user:pass@proxy](<http://user:pass@proxy>)", then you'd get HTTP proxy [http://proxy](<http://proxy>) with user user and password pass.

Returns:

- `str` –

  str

### all\_proxy\_passwd

```
all_proxy_passwd: str
```

Return the `all-proxy-passwd` option value.

Set password for --all-proxy option.

Returns:

- `str` –

  str

### all\_proxy\_user

```
all_proxy_user: str
```

Return the `all-proxy-user` option value.

Set user for --all-proxy option.

Returns:

- `str` –

  str

### allow\_overwrite

```
allow_overwrite: bool
```

Return the `allow-overwrite` option value.

Restart download from scratch if the corresponding control file doesn't exist.

See also --auto-file-renaming option. Default: false.

Returns:

- `bool` –

  bool

### allow\_piece\_length\_change

```
allow_piece_length_change: bool
```

Return the `allow-piece-length-change` option value.

If false is given, aria2 aborts download when a piece length is different from one in a control file.

If true is given, you can proceed but some download progress will be lost. Default: false.

Returns:

- `bool` –

  bool

### always\_resume

```
always_resume: bool
```

Return the `always-resume` option value.

Always resume download.

If true is given, aria2 always tries to resume download and if resume is not possible, aborts download. If false is given, when all given URIs do not support resume or aria2 encounters N URIs which does not support resume (N is the value specified using --max-resume-failure-tries option), aria2 downloads file from scratch. See --max-resume-failure-tries option. Default: true.

Returns:

- `bool` –

  bool

### api

```
api: API = api
```

A reference to the aria2 API instance that handles these options.

### are\_global

```
are_global: bool
```

Tell if options are global, or tied to a Download object.

Returns:

- `bool` –

  Whether these options are global.

### async\_dns

```
async_dns: bool
```

Return the `async-dns` option value.

Enable asynchronous DNS.

Default: True.

Returns:

- `bool` –

  bool

### async\_dns\_server

```
async_dns_server: list[str]
```

Return the `async-dns-server` option value.

Comma separated list of DNS server address used in asynchronous DNS resolver.

Usually asynchronous DNS resolver reads DNS server addresses from /etc/resolv.conf. When this option is used, it uses DNS servers specified in this option instead of ones in /etc/resolv.conf. You can specify both IPv4 and IPv6 address. This option is useful when the system does not have /etc/resolv.conf and user does not have the permission to create it.

Returns:

- `list[str]` –

  list of str

### auto\_file\_renaming

```
auto_file_renaming: bool
```

Return the `auto-file-renaming` option value.

Rename file name if the same file already exists.

This option works only in HTTP(S)/FTP download. The new file name has a dot and a number(1..9999) appended after the name, but before the file extension, if any. Default: true.

Returns:

- `bool` –

  bool

### auto\_save\_interval

```
auto_save_interval: int
```

Save a control file (\*.aria2) every SEC seconds.

If 0 is given, a control file is not saved during download. aria2 saves a control file when it stops regardless of the value. The possible values are between 0 to 600. Default: 60.

Returns:

- `int` –

  int

### bt\_detach\_seed\_only

```
bt_detach_seed_only: bool
```

Return the `bt-detach-seed-only` option value.

Exclude seed only downloads when counting concurrent active downloads (See -j option).

This means that if -j3 is given and this option is turned on and 3 downloads are active and one of those enters seed mode, then it is excluded from active download count (thus it becomes 2), and the next download waiting in queue gets started. But be aware that seeding item is still recognized as active download in RPC method. Default: false.

Returns:

- `bool` –

  bool

### bt\_enable\_hook\_after\_hash\_check

```
bt_enable_hook_after_hash_check: bool
```

Return the `bt-enable-hook-after-hash-check` option value.

Allow hook command invocation after hash check (see -V option) in BitTorrent download.

By default, when hash check succeeds, the command given by --on-bt-download-complete is executed. To disable this action, give false to this option. Default: true.

Returns:

- `bool` –

  bool

### bt\_enable\_lpd

```
bt_enable_lpd: bool
```

Return the `bt-enable-lpd` option value.

Enable Local Peer Discovery.

If a private flag is set in a torrent, aria2 doesn't use this feature for that download even if true is given. Default: false.

Returns:

- `bool` –

  bool

### bt\_exclude\_tracker

```
bt_exclude_tracker: list[str]
```

Return the `bt-exclude-tracker` option value.

Comma separated list of BitTorrent tracker's announce URI to remove.

You can use special value \* which matches all URIs, thus removes all announce URIs. When specifying \* in shell command-line, don't forget to escape or quote it. See also --bt-tracker option.

Returns:

- `list[str]` –

  list of str

### bt\_external\_ip

```
bt_external_ip: str
```

Return the `bt-external-ip` option value.

Specify the external IP address to use in BitTorrent download and DHT.

It may be sent to BitTorrent tracker. For DHT, this option should be set to report that local node is downloading a particular torrent. This is critical to use DHT in a private network. Although this function is named external, it can accept any kind of IP addresses.

Returns:

- `str` –

  str

### bt\_force\_encryption

```
bt_force_encryption: bool
```

Return the `bt-force-encryption` option value.

Requires BitTorrent message payload encryption with arc4.

This is a shorthand of --bt-require-crypto --bt-min-crypto-level=arc4. This option does not change the option value of those options. If true is given, deny legacy BitTorrent handshake and only use Obfuscation handshake and always encrypt message payload. Default: false.

Returns:

- `bool` –

  bool

### bt\_hash\_check\_seed

```
bt_hash_check_seed: bool
```

Return the `bt-hash-check-seed` option value.

If true is given, after hash check using --check-integrity option and file is complete, continue to seed file.

If you want to check file and download it only when it is damaged or incomplete, set this option to false. This option has effect only on BitTorrent download. Default: true

Returns:

- `bool` –

  bool

### bt\_lpd\_interface

```
bt_lpd_interface: str
```

Return the `bt-lpd-interface` option value.

Use given interface for Local Peer Discovery.

If this option is not specified, the default interface is chosen. You can specify interface name and IP address. Possible Values: interface, IP address.

Returns:

- `str` –

  str

### bt\_max\_open\_files

```
bt_max_open_files: int
```

Return the `bt-max-open-files` option value.

Specify maximum number of files to open in multi-file BitTorrent/Metalink download globally.

Default: 100.

Returns:

- `int` –

  int

### bt\_max\_peers

```
bt_max_peers: int
```

Return the `bt-max-peers` option value.

Specify the maximum number of peers per torrent. 0 means unlimited.

See also --bt-request-peer-speed-limit option. Default: 55.

Returns:

- `int` –

  int

### bt\_metadata\_only

```
bt_metadata_only: bool
```

Return the `bt-metadata-only` option value.

Download meta data only.

The file(s) described in meta data will not be downloaded. This option has effect only when BitTorrent Magnet URI is used. See also --bt-save-metadata option. Default: false.

Returns:

- `bool` –

  bool

### bt\_min\_crypto\_level

```
bt_min_crypto_level: str
```

Return the `bt-min-crypto-level` option value.

Set minimum level of encryption method (plain/arc4).

If several encryption methods are provided by a peer, aria2 chooses the lowest one which satisfies the given level. Default: plain.

Returns:

- `str` –

  str

### bt\_prioritize\_piece

```
bt_prioritize_piece: str
```

Return the `bt-prioritize-piece` option value.

Try to download first and last pieces of each file first (head\[=`<SIZE>`\],tail\[=`<SIZE>`\]).

This is useful for previewing files. The argument can contain 2 keywords: head and tail. To include both keywords, they must be separated by comma. These keywords can take one parameter, SIZE. For example, if head=`<SIZE>` is specified, pieces in the range of first SIZE bytes of each file get higher priority. tail=`<SIZE>` means the range of last SIZE bytes of each file. SIZE can include K or M (1K = 1024, 1M = 1024K). If SIZE is omitted, SIZE=1M is used.

Returns:

- `str` –

  str

### bt\_remove\_unselected\_file

```
bt_remove_unselected_file: bool
```

Return the `bt-remove-unselected-file` option value.

Removes the unselected files when download is completed in BitTorrent.

To select files, use --select-file option. If it is not used, all files are assumed to be selected. Please use this option with care because it will actually remove files from your disk. Default: false.

Returns:

- `bool` –

  bool

### bt\_request\_peer\_speed\_limit

```
bt_request_peer_speed_limit: int
```

Return the `bt-request-peer-speed-limit` option value.

If the whole download speed of every torrent is lower than SPEED, aria2 temporarily increases the number of peers to try for more download speed.

Configuring this option with your preferred download speed can increase your download speed in some cases. You can append K or M (1K = 1024, 1M = 1024K). Default: 50K.

Returns:

- `int` –

  int

### bt\_require\_crypto

```
bt_require_crypto: bool
```

Return the `bt-require-crypto` option value.

If true is given, aria2 doesn't accept and establish connection with legacy BitTorrent handshake (BitTorrent protocol).

Thus aria2 always uses Obfuscation handshake. Default: false.

Returns:

- `bool` –

  bool

### bt\_save\_metadata

```
bt_save_metadata: bool
```

Return the `bt-save-metadata` option value.

Save meta data as ".torrent" file.

This option has effect only when BitTorrent Magnet URI is used. The file name is hex encoded info hash with suffix ".torrent". The directory to be saved is the same directory where download file is saved. If the same file already exists, meta data is not saved. See also --bt-metadata-only option. Default: false.

Returns:

- `bool` –

  bool

### bt\_seed\_unverified

```
bt_seed_unverified: bool
```

Return the `bt-seed-unverified` option value.

Seed previously downloaded files without verifying piece hashes.

Default: False.

Returns:

- `bool` –

  bool

### bt\_stop\_timeout

```
bt_stop_timeout: int
```

Return the `bt-stop-timeout` option value.

Stop BitTorrent download if download speed is 0 in consecutive SEC seconds.

If 0 is given, this feature is disabled. Default: 0.

Returns:

- `int` –

  int

### bt\_tracker

```
bt_tracker: list[str]
```

Return the `bt-tracker` option value.

Comma separated list of additional BitTorrent tracker's announce URI.

These URIs are not affected by --bt-exclude-tracker option because they are added after URIs in --bt-exclude-tracker option are removed.

Returns:

- `list[str]` –

  list of str

### bt\_tracker\_connect\_timeout

```
bt_tracker_connect_timeout: int
```

Return the `bt-tracker-connect-timeout` option value.

Set the connect timeout in seconds to establish connection to tracker.

After the connection is established, this option makes no effect and --bt-tracker-timeout option is used instead. Default: 60.

Returns:

- `int` –

  int

### bt\_tracker\_interval

```
bt_tracker_interval: int
```

Return the `bt-tracker-interval` option value.

Set the interval in seconds between tracker requests.

This completely overrides interval value and aria2 just uses this value and ignores the min interval and interval value in the response of tracker. If 0 is set, aria2 determines interval based on the response of tracker and the download progress. Default: 0.

Returns:

- `int` –

  int

### bt\_tracker\_timeout

```
bt_tracker_timeout: int
```

Return the `bt-tracker-timeout` option value.

Set timeout in seconds.

Default: 60.

Returns:

- `int` –

  int

### ca\_certificate

```
ca_certificate: str
```

Return the `ca-certificate` option value.

Use the certificate authorities in FILE to verify the peers.

The certificate file must be in PEM format and can contain multiple CA certificates. Use --check-certificate option to enable verification.

> [!NOTE]
>
> If you build with OpenSSL or the recent version of GnuTLS which has gnutls\_certificateset\_x509\_system\_trust() function and the library is properly configured to locate the system-wide CA certificates store, aria2 will automatically load those certificates at the startup.

> [!NOTE]
>
> WinTLS and AppleTLS do not support this option. Instead you will have to import the certificate into the OS trust store.

Returns:

- `str` –

  str

### certificate

```
certificate: str
```

Return the `certificate` option value.

Use the client certificate in FILE.

The certificate must be either in PKCS12 (.p12, .pfx) or in PEM format.

PKCS12 files must contain the certificate, a key and optionally a chain of additional certificates. Only PKCS12 files with a blank import password can be opened!

When using PEM, you have to specify the private key via --private-key as well.

> [!NOTE]
>
> WinTLS does not support PEM files at the moment. Users have to use PKCS12 files.

> [!NOTE]
>
> AppleTLS users should use the KeyChain Access utility to import the client certificate and get the SHA-1 fingerprint from the Information dialog corresponding to that certificate. To start aria2c use --certificate=`<SHA-1>`. Alternatively PKCS12 files are also supported. PEM files, however, are not supported.

Returns:

- `str` –

  str

### check\_certificate

```
check_certificate: bool
```

Return the `check-certificate` option value.

Verify the peer using certificates specified in --ca-certificate option.

Default: True.

Returns:

- `bool` –

  bool

### check\_integrity

```
check_integrity: bool
```

Return the `check-integrity` option value.

Check file integrity by validating piece hashes or a hash of entire file.

This option has effect only in BitTorrent, Metalink downloads with checksums or HTTP(S)/FTP downloads with --checksum option. If piece hashes are provided, this option can detect damaged portions of a file and re-download them. If a hash of entire file is provided, hash check is only done when file has been already downloaded. This is determined by file length. If hash check fails, file is re-downloaded from scratch. If both piece hashes and a hash of entire file are provided, only piece hashes are used. Default: false.

Returns:

- `bool` –

  bool

### checksum

```
checksum: str
```

Return the `checksum` option value.

Set checksum (`<TYPE>=<DIGEST>`).

TYPE is hash type. The supported hash type is listed in Hash Algorithms in aria2c -v. DIGEST is hex digest. For example, setting sha-1 digest looks like this: sha-1=0192ba11326fe2298c8cb4de616f4d4140213838 This option applies only to HTTP(S)/FTP downloads.

Returns:

- `str` –

  str

### conditional\_get

```
conditional_get: bool
```

Return the `conditional-get` option value.

Download file only when the local file is older than remote file.

This function only works with HTTP(S) downloads only. It does not work if file size is specified in Metalink. It also ignores Content-Disposition header. If a control file exists, this option will be ignored. This function uses If-Modified-Since header to get only newer file conditionally. When getting modification time of local file, it uses user supplied file name (see --out option) or file name part in URI if --out is not specified. To overwrite existing file, --allow-overwrite is required. Default: false.

Returns:

- `bool` –

  bool

### conf\_path

```
conf_path: str
```

Return the `conf-path` option value.

Change the configuration file path to PATH.

Default: $HOME/.aria2/aria2.conf if present, otherwise $XDG\_CONFIG\_HOME/aria2/aria2.conf.

Returns:

- `str` –

  str

### connect\_timeout

```
connect_timeout: int
```

Return the `connect-timeout` option value.

Set the connect timeout in seconds to establish connection to HTTP/FTP/proxy server.

After the connection is established, this option makes no effect and --timeout option is used instead. Default: 60.

Returns:

- `int` –

  int

### console\_log\_level

```
console_log_level: str
```

Return the `console-log-level` option value.

Set log level to output to console.

LEVEL is either debug, info, notice, warn or error. Default: notice.

Returns:

- `str` –

  str

### continue\_downloads

```
continue_downloads: bool
```

Return the `continue-downloads` option value.

Continue downloading a partially downloaded file.

Use this option to resume a download started by a web browser or another program which downloads files sequentially from the beginning. Currently this option is only applicable to HTTP(S)/FTP downloads.

Returns:

- `bool` –

  bool

### daemon

```
daemon: bool
```

Return the `daemon` option value.

Run as daemon.

The current working directory will be changed to / and standard input, standard output and standard error will be redirected to /dev/null. Default: false.

Returns:

- `bool` –

  bool

### deferred\_input

```
deferred_input: bool
```

Return the `deferred-input` option value.

If true is given, aria2 does not read all URIs and options from file specified by --input-file option at startup, but it reads one by one when it needs later.

This may reduce memory usage if input file contains a lot of URIs to download. If false is given, aria2 reads all URIs and options at startup. Default: false.

> [!WARNING]
>
> \--deferred-input option will be disabled when --save-session is used together.

Returns:

- `bool` –

  bool

### dht\_entry\_point

```
dht_entry_point: str
```

Return the `dht-entry-point` option value.

Set host and port as an entry point to IPv4 DHT network (`<HOST>`:`<PORT>`).

Returns:

- `str` –

  str

### dht\_entry\_point6

```
dht_entry_point6: str
```

Return the `dht-entry-point6` option value.

Set host and port as an entry point to IPv6 DHT network (`<HOST>`:`<PORT>`).

Returns:

- `str` –

  str

### dht\_file\_path

```
dht_file_path: str
```

Return the `dht-file-path` option value.

Change the IPv4 DHT routing table file to PATH.

Default: $HOME/.aria2/dht.dat if present, otherwise $XDG\_CACHE\_HOME/aria2/dht.dat.

Returns:

- `str` –

  str

### dht\_file\_path6

```
dht_file_path6: str
```

Return the `dht-file-path6` option value.

Change the IPv6 DHT routing table file to PATH.

Default: $HOME/.aria2/dht6.dat if present, otherwise $XDG\_CACHE\_HOME/aria2/dht6.dat.

Returns:

- `str` –

  str

### dht\_listen\_addr6

```
dht_listen_addr6: str
```

Return the `dht-listen-addr6` option value.

Specify address to bind socket for IPv6 DHT.

It should be a global unicast IPv6 address of the host.

Returns:

- `str` –

  str

### dht\_listen\_port

```
dht_listen_port: str
```

Return the `dht-listen-port` option value.

Set UDP listening port used by DHT(IPv4, IPv6) and UDP tracker.

Multiple ports can be specified by using ,, for example: 6881,6885. You can also use - to specify a range: 6881-6999. , and - can be used together. Default: 6881-6999.

> [!NOTE]
>
> Make sure that the specified ports are open for incoming UDP traffic.

Returns:

- `str` –

  str

### dht\_message\_timeout

```
dht_message_timeout: int
```

Return the `dht-message-timeout` option value.

Set timeout in seconds.

Default: 10.

Returns:

- `int` –

  int

### dir

```
dir: str
```

Return the `dir` option value.

The directory to store the downloaded file.

Returns:

- `str` –

  str

### disable\_ipv6

```
disable_ipv6: bool
```

Return the `disable-ipv6` option value.

Disable IPv6.

This is useful if you have to use broken DNS and want to avoid terribly slow AAAA record lookup. Default: false.

Returns:

- `bool` –

  bool

### disk\_cache

```
disk_cache: int
```

Return the `disk-cache` option value.

Enable disk cache.

If SIZE is 0, the disk cache is disabled. This feature caches the downloaded data in memory, which grows to at most SIZE bytes. The cache storage is created for aria2 instance and shared by all downloads. The one advantage of the disk cache is reduce the disk I/O because the data are written in larger unit and it is reordered by the offset of the file. If hash checking is involved and the data are cached in memory, we don't need to read them from the disk. SIZE can include K or M (1K = 1024, 1M = 1024K). Default: 16M.

Returns:

- `int` –

  int

### download

```
download: Download | None = download
```

A reference to the download object for which these options apply.

If none, it means these are global options.

### download\_result

```
download_result: str
```

Return the `download-result` option value.

This option changes the way Download Results is formatted.

If OPT is default, print GID, status, average download speed and path/URI. If multiple files are involved, path/URI of first requested file is printed and remaining ones are omitted. If OPT is full, print GID, status, average download speed, percentage of progress and path/URI. The percentage of progress and path/URI are printed for each requested file in each row. If OPT is hide, Download Results is hidden. Default: default.

Returns:

- `str` –

  str

### dry\_run

```
dry_run: bool
```

Return the `dry-run` option value.

If true is given, aria2 just checks whether the remote file is available and doesn't download data.

This option has effect on HTTP/FTP download. BitTorrent downloads are canceled if true is specified. Default: false.

Returns:

- `bool` –

  bool

### dscp

```
dscp: str
```

Return the `dscp` option value.

Set DSCP value in outgoing IP packets of BitTorrent traffic for QoS.

This parameter sets only DSCP bits in TOS field of IP packets, not the whole field. If you take values from /usr/include/netinet/ip.h divide them by 4 (otherwise values would be incorrect, e.g. your CS1 class would turn into CS4). If you take commonly used values from RFC, network vendors' documentation, Wikipedia or any other source, use them as they are.

Returns:

- `str` –

  str

### enable\_color

```
enable_color: bool
```

Return the `enable-color` option value.

Enable color output for a terminal.

Default: True.

Returns:

- `bool` –

  bool

### enable\_dht

```
enable_dht: bool
```

Return the `enable-dht` option value.

Enable IPv4 DHT functionality.

It also enables UDP tracker support. If a private flag is set in a torrent, aria2 doesn't use DHT for that download even if true is given. Default: true.

Returns:

- `bool` –

  bool

### enable\_dht6

```
enable_dht6: bool
```

Return the `enable-dht6` option value.

Enable IPv6 DHT functionality.

If a private flag is set in a torrent, aria2 doesn't use DHT for that download even if true is given. Use --dht-listen-port option to specify port number to listen on. See also --dht-listen-addr6 option.

Returns:

- `bool` –

  bool

### enable\_http\_keep\_alive

```
enable_http_keep_alive: bool
```

Return the `enable-http-keep-alive` option value.

Enable HTTP/1.1 persistent connection.

Default: True.

Returns:

- `bool` –

  bool

### enable\_http\_pipelining

```
enable_http_pipelining: bool
```

Return the `enable-http-pipelining` option value.

Enable HTTP/1.1 pipelining.

Default: False.

> [!NOTE]
>
> In performance perspective, there is usually no advantage to enable this option.

Returns:

- `bool` –

  bool

### enable\_mmap

```
enable_mmap: bool
```

Return the `enable-mmap` option value.

Map files into memory.

This option may not work if the file space is not pre-allocated. See --file-allocation. Default: false.

Returns:

- `bool` –

  bool

### enable\_peer\_exchange

```
enable_peer_exchange: bool
```

Return the `enable-peer-exchange` option value.

Enable Peer Exchange extension.

If a private flag is set in a torrent, this feature is disabled for that download even if true is given. Default: True.

Returns:

- `bool` –

  bool

### enable\_rpc

```
enable_rpc: bool
```

Return the `enable-rpc` option value.

Enable JSON-RPC/XML-RPC server.

It is strongly recommended to set secret authorization token using --rpc-secret option. See also --rpc-listen-port option. Default: false

Returns:

- `bool` –

  bool

### event\_poll

```
event_poll: str
```

Specify the method for polling events.

The possible values are epoll, kqueue, port, poll and select. For each epoll, kqueue, port and poll, it is available if system supports it. epoll is available on recent Linux. kqueue is available on various \*BSD systems including Mac OS X. port is available on Open Solaris. The default value may vary depending on the system you use.

Returns:

- `str` –

  str

### file\_allocation

```
file_allocation: str
```

Return the `file-allocation` option value.

Specify file allocation method.

Possible Values: `none`, `prealloc`, `trunc`, `falloc`.

- `none`: Doesn't pre-allocate file space.
- `prealloc`: Pre-allocates file space before download begins. This may take some time depending on the size of the file.
- `falloc`: If you are using newer file systems such as ext4 (with extents support), btrfs, xfs or NTFS(MinGW build only), falloc is your best choice. It allocates large(few GiB) files almost instantly. Don't use falloc with legacy file systems such as ext3 and FAT32 because it takes almost same time as prealloc and it blocks aria2 entirely until allocation finishes. falloc may not be available if your system doesn't have posix\_fallocate(3) function.
- `trunc`: Uses ftruncate(2) system call or platform-specific counterpart to truncate a file to a specified length.

Default: `prealloc`.

> [!WARNING]
>
> Using trunc seemingly allocates disk space very quickly, but what it actually does is that it sets file length metadata in file system, and does not allocate disk space at all. This means that it does not help avoiding fragmentation.

> [!NOTE]
>
> In multi file torrent downloads, the files adjacent forward to the specified files are also allocated if they share the same piece.

Returns:

- `str` –

  str

### follow\_metalink

```
follow_metalink: str
```

Return the `follow-metalink` option value.

If true or mem is specified, when a file whose suffix is .meta4 or .metalink or content type of application/metalink4+xml or application/metalink+xml is downloaded, aria2 parses it as a metalink file and downloads files mentioned in it.

If mem is specified, a metalink file is not written to the disk, but is just kept in memory. If false is specified, the .metalink file is downloaded to the disk, but is not parsed as a metalink file and its contents are not downloaded. Default: true.

Returns:

- `str` –

  str

### follow\_torrent

```
follow_torrent: str
```

Return the `follow-torrent` option value.

If true or mem is specified, when a file whose suffix is .torrent or content type is application/x-bittorrent is downloaded, aria2 parses it as a torrent file and downloads files mentioned in it.

If mem is specified, a torrent file is not written to the disk, but is just kept in memory. If false is specified, the .torrent file is downloaded to the disk, but is not parsed as a torrent and its contents are not downloaded. Default: true.

Returns:

- `str` –

  str

### force\_save

```
force_save: bool
```

Return the `force-save` option value.

Save download with --save-session option even if the download is completed or removed.

This option also saves control file in that situations. This may be useful to save BitTorrent seeding which is recognized as completed state. Default: false.

Returns:

- `bool` –

  bool

### force\_sequential

```
force_sequential: bool
```

Return the `force-sequential` option value.

Fetch URIs in the command-line sequentially and download each URI in a separate session, like the usual command-line download utilities.

Default: False.

Returns:

- `bool` –

  bool

### ftp\_passwd

```
ftp_passwd: str
```

Return the `ftp-passwd` option value.

Set FTP password. This affects all URIs.

If user name is embedded but password is missing in URI, aria2 tries to resolve password using .netrc. If password is found in .netrc, then use it as password. If not, use the password specified in this option. Default: ARIA2USER@.

Returns:

- `str` –

  str

### ftp\_pasv

```
ftp_pasv: bool
```

Return the `ftp-pasv` option value.

Use the passive mode in FTP.

If false is given, the active mode will be used. Default: true.

> [!NOTE]
>
> This option is ignored for SFTP transfer.

Returns:

- `bool` –

  bool

### ftp\_proxy

```
ftp_proxy: str
```

Return the `ftp-proxy` option value.

Use a proxy server for FTP.

To override a previously defined proxy, use "". See also the --all-proxy option. This affects all ftp downloads. The format of PROXY is `[http://][USER:PASSWORD@]HOST[:PORT]`.

Returns:

- `str` –

  str

### ftp\_proxy\_passwd

```
ftp_proxy_passwd: str
```

Return the `ftp-proxy-passwd` option value.

Set password for --ftp-proxy option.

Returns:

- `str` –

  str

### ftp\_proxy\_user

```
ftp_proxy_user: str
```

Return the `ftp-proxy-user` option value.

Set user for --ftp-proxy option.

Returns:

- `str` –

  str

### ftp\_reuse\_connection

```
ftp_reuse_connection: bool
```

Return the `ftp-reuse-connection` option value.

Reuse connection in FTP.

Default: True.

Returns:

- `bool` –

  bool

### ftp\_type

```
ftp_type: str
```

Return the `ftp-type` option value.

Set FTP transfer type.

TYPE is either binary or ascii. Default: binary.

> [!NOTE]
>
> This option is ignored for SFTP transfer.

Returns:

- `str` –

  str

### ftp\_user

```
ftp_user: str
```

Return the `ftp-user` option value.

Set FTP user. This affects all URIs.

Default: anonymous.

Returns:

- `str` –

  str

### gid

```
gid: str
```

Return the `gid` option value.

Set GID manually.

aria2 identifies each download by the ID called GID. The GID must be hex string of 16 characters, thus \[0-9a-zA-Z\] are allowed and leading zeros must not be stripped. The GID all 0 is reserved and must not be used. The GID must be unique, otherwise error is reported and the download is not added. This option is useful when restoring the sessions saved using --save-session option. If this option is not used, new GID is generated by aria2.

Returns:

- `str` –

  str

### hash\_check\_only

```
hash_check_only: bool
```

Return the `hash-check-only` option value.

If true is given, after hash check using --check-integrity option, abort download whether or not download is complete.

Default: False.

Returns:

- `bool` –

  bool

### header

```
header: str | list[str]
```

Return the `header` option value.

Append HEADER to HTTP request header.

You can use this option repeatedly to specify more than one header:

```
$ aria2c --header="X-A: b78" --header="X-B: 9J1" "http://host/file"
```

Returns:

- `str | list[str]` –

  The header string or list of header strings.

### http\_accept\_gzip

```
http_accept_gzip: bool
```

Return the `http-accept-gzip` option value.

Send Accept: deflate, gzip request header and inflate response if remote server responds with Content-Encoding: gzip or Content-Encoding: deflate.

Default: False.

> [!NOTE]
>
> Some server responds with Content-Encoding: gzip for files which itself is gzipped file. aria2 inflates them anyway because of the response header.

Returns:

- `bool` –

  bool

### http\_auth\_challenge

```
http_auth_challenge: bool
```

Return the `http-auth-challenge` option value.

Send HTTP authorization header only when it is requested by the server.

If false is set, then authorization header is always sent to the server. There is an exception: if user name and password are embedded in URI, authorization header is always sent to the server regardless of this option. Default: false.

Returns:

- `bool` –

  bool

### http\_no\_cache

```
http_no_cache: bool
```

Return the `http-no-cache` option value.

Send Cache-Control: no-cache and Pragma: no-cache header to avoid cached content.

If false is given, these headers are not sent and you can add Cache-Control header with a directive you like using --header option. Default: false.

Returns:

- `bool` –

  bool

### http\_passwd

```
http_passwd: str
```

Return the `http-passwd` option value.

Set HTTP password. This affects all URIs.

Returns:

- `str` –

  str

### http\_proxy

```
http_proxy: str
```

Return the `http-proxy` option value.

Use a proxy server for HTTP.

To override a previously defined proxy, use "". See also the --all-proxy option. This affects all http downloads. The format of PROXY is `[http://][USER:PASSWORD@]HOST[:PORT]`.

Returns:

- `str` –

  str

### http\_proxy\_passwd

```
http_proxy_passwd: str
```

Return the `http-proxy-passwd` option value.

Set password for --http-proxy.

Returns:

- `str` –

  str

### http\_proxy\_user

```
http_proxy_user: str
```

Return the `http-proxy-user` option value.

Set user for --http-proxy.

Returns:

- `str` –

  str

### http\_user

```
http_user: str
```

Return the `http-user` option value.

Set HTTP user. This affects all URIs.

Returns:

- `str` –

  str

### https\_proxy

```
https_proxy: str
```

Return the `https-proxy` option value.

Use a proxy server for HTTPS.

To override a previously defined proxy, use "". See also the --all-proxy option. This affects all https download. The format of PROXY is `[http://][USER:PASSWORD@]HOST[:PORT]`.

Returns:

- `str` –

  str

### https\_proxy\_passwd

```
https_proxy_passwd: str
```

Return the `https-proxy-passwd` option value.

Set password for --https-proxy.

Returns:

- `str` –

  str

### https\_proxy\_user

```
https_proxy_user: str
```

Return the `https-proxy-user` option value.

Set user for --https-proxy.

Returns:

- `str` –

  str

### human\_readable

```
human_readable: bool
```

Return the `human-readable` option value.

Print sizes and speed in human readable format (e.g., 1.2Ki, 3.4Mi) in the console readout.

Default: True.

Returns:

- `bool` –

  bool

### index\_out

```
index_out: str | list[str]
```

Return the `index-out` option value.

Set file path for file with index=INDEX (`<INDEX>=<PATH>`).

You can find the file index using the --show-files option. PATH is a relative path to the path specified in --dir option. You can use this option multiple times. Using this option, you can specify the output file names of BitTorrent downloads.

Returns:

- `str | list[str]` –

  The index/path string or list of index/path strings.

### input\_file

```
input_file: str
```

Return the `input-file` option value.

Downloads the URIs listed in FILE.

You can specify multiple sources for a single entity by putting multiple URIs on a single line separated by the TAB character. Additionally, options can be specified after each URI line. Option lines must start with one or more white space characters (SPACE or TAB) and must only contain one option per line. Input files can use gzip compression. When FILE is specified as -, aria2 will read the input from stdin. See the Input File subsection for details. See also the --deferred-input option. See also the --save-session option.

Returns:

- `str` –

  str

### interface

```
interface: str
```

Return the `interface` option value.

Bind sockets to given interface.

You can specify interface name, IP address and host name. Possible Values: interface, IP address, host name.

> [!NOTE]
>
> If an interface has multiple addresses, it is highly recommended to specify IP address explicitly. See also --disable-ipv6. If your system doesn't have getifaddrs(3), this option doesn't accept interface name.

Returns:

- `str` –

  str

### keep\_unfinished\_download\_result

```
keep_unfinished_download_result: bool
```

Return the `keep-unfinished-download-result` option value.

Keep unfinished download results even if doing so exceeds --max-download-result.

This is useful if all unfinished downloads must be saved in session file (see --save-session option). Please keep in mind that there is no upper bound to the number of unfinished download result to keep. If that is undesirable, turn this option off. Default: true.

Returns:

- `bool` –

  bool

### listen\_port

```
listen_port: str
```

Return the `listen-port` option value.

Set TCP port number for BitTorrent downloads.

Multiple ports can be specified by using, for example: 6881,6885. You can also use - to specify a range: 6881-6999. , and - can be used together: 6881-6889, 6999. Default: 6881-6999

> [!NOTE]
>
> Make sure that the specified ports are open for incoming TCP traffic.

Returns:

- `str` –

  str

### load\_cookies

```
load_cookies: str
```

Return the `load-cookies` option value.

Load Cookies from FILE using the Firefox3 format (SQLite3), Chromium/Google Chrome (SQLite3) and the Mozilla/Firefox(1.x/2.x)/Netscape format.

> [!NOTE]
>
> If aria2 is built without libsqlite3, then it doesn't support Firefox3 and Chromium/Google Chrome cookie format.

Returns:

- `str` –

  str

### log

```
log: str
```

Return the `log` option value.

The file name of the log file.

If - is specified, log is written to stdout. If empty string("") is specified, or this option is omitted, no log is written to disk at all.

Returns:

- `str` –

  str

### log\_level

```
log_level: str
```

Return the `log-level` option value.

Set log level to output.

LEVEL is either debug, info, notice, warn or error. Default: debug.

Returns:

- `str` –

  str

### lowest\_speed\_limit

```
lowest_speed_limit: int
```

Return the `lowest-speed-limit` option value.

Close connection if download speed is lower than or equal to this value(bytes per sec).

0 means aria2 does not have a lowest speed limit. You can append K or M (1K = 1024, 1M = 1024K). This option does not affect BitTorrent downloads. Default: 0.

Returns:

- `int` –

  int

### max\_concurrent\_downloads

```
max_concurrent_downloads: int
```

Return the `max-concurrent-downloads` option value.

Set the maximum number of parallel downloads for every queue item.

See also the --split option. Default: 5.

Returns:

- `int` –

  int

### max\_connection\_per\_server

```
max_connection_per_server: int
```

Return the `max-connection-per-server` option value.

The maximum number of connections to one server for each download.

Default: 1.

Returns:

- `int` –

  int

### max\_download\_limit

```
max_download_limit: int
```

Return the `max-download-limit` option value.

Set max download speed per each download in bytes/sec.

0 means unrestricted. You can append K or M (1K = 1024, 1M = 1024K). To limit the overall download speed, use --max-overall-download-limit option. Default: 0.

Returns:

- `int` –

  int

### max\_download\_result

```
max_download_result: int
```

Return the `max-download-result` option value.

Set maximum number of download result kept in memory.

The download results are completed/error/removed downloads. The download results are stored in FIFO queue and it can store at most NUM download results. When queue is full and new download result is created, oldest download result is removed from the front of the queue and new one is pushed to the back. Setting big number in this option may result high memory consumption after thousands of downloads. Specifying 0 means no download result is kept. Note that unfinished downloads are kept in memory regardless of this option value. See --keep-unfinished-download-result option. Default: 1000.

Returns:

- `int` –

  int

### max\_file\_not\_found

```
max_file_not_found: int
```

Return the `max-file-not-found` option value.

If aria2 receives "file not found" status from the remote HTTP/FTP servers NUM times without getting a single byte, then force the download to fail.

Specify 0 to disable this option. This options is effective only when using HTTP/FTP servers. The number of retry attempt is counted toward --max-tries, so it should be configured too.

Default: 0.

Returns:

- `int` –

  int

### max\_mmap\_limit

```
max_mmap_limit: int
```

Return the `max-mmap-limit` option value.

Set the maximum file size to enable mmap (see --enable-mmap option).

The file size is determined by the sum of all files contained in one download. For example, if a download contains 5 files, then file size is the total size of those files. If file size is strictly greater than the size specified in this option, mmap will be disabled. Default: 9223372036854775807.

Returns:

- `int` –

  int

### max\_overall\_download\_limit

```
max_overall_download_limit: int
```

Return the `max-overall-download-limit` option value.

Set max overall download speed in bytes/sec.

0 means unrestricted. You can append K or M (1K = 1024, 1M = 1024K). To limit the download speed per download, use --max-download-limit option. Default: 0.

Returns:

- `int` –

  int

### max\_overall\_upload\_limit

```
max_overall_upload_limit: int
```

Return the `max-overall-upload-limit` option value.

Set max overall upload speed in bytes/sec.

0 means unrestricted. You can append K or M (1K = 1024, 1M = 1024K). To limit the upload speed per torrent, use --max-upload-limit option. Default: 0.

Returns:

- `int` –

  int

### max\_resume\_failure\_tries

```
max_resume_failure_tries: int
```

Return the `max-resume-failure-tries` option value.

When used with --always-resume=false, aria2 downloads file from scratch when aria2 detects N number of URIs that does not support resume.

If N is 0, aria2 downloads file from scratch when all given URIs do not support resume. See --always-resume option. Default: 0.

Returns:

- `int` –

  int

### max\_tries

```
max_tries: int
```

Return the `max-tries` option value.

Set number of tries.

0 means unlimited. See also --retry-wait. Default: 5.

Returns:

- `int` –

  int

### max\_upload\_limit

```
max_upload_limit: int
```

Return the `max-upload-limit` option value.

Set max upload speed per each torrent in bytes/sec.

0 means unrestricted. You can append K or M (1K = 1024, 1M = 1024K). To limit the overall upload speed, use --max-overall-upload-limit option. Default: 0.

Returns:

- `int` –

  int

### metalink\_base\_uri

```
metalink_base_uri: str
```

Return the `metalink-base-uri` option value.

Specify base URI to resolve relative URI in metalink:url and metalink:metaurl element in a metalink file stored in local disk.

If URI points to a directory, URI must end with /.

Returns:

- `str` –

  str

### metalink\_enable\_unique\_protocol

```
metalink_enable_unique_protocol: bool
```

Return the `metalink-enable-unique-protocol` option value.

If true is given and several protocols are available for a mirror in a metalink file, aria2 uses one of them.

Use --metalink-preferred-protocol option to specify the preference of protocol. Default: true.

Returns:

- `bool` –

  bool

### metalink\_file

```
metalink_file: str
```

Return the `metalink-file` option value.

The file path to ".meta4" and ".metalink" file.

Reads input from stdin when - is specified. You are not required to use this option because you can specify ".metalink" files without --metalink-file.

Returns:

- `str` –

  str

### metalink\_language

```
metalink_language: str
```

Return the `metalink-language` option value.

The language of the file to download.

Returns:

- `str` –

  str

### metalink\_location

```
metalink_location: list[str]
```

Return the `metalink-location` option value.

The location of the preferred server.

A comma-delimited list of locations is acceptable, for example, jp,us.

Returns:

- `list[str]` –

  list of str

### metalink\_os

```
metalink_os: str
```

Return the `metalink-os` option value.

The operating system of the file to download.

Returns:

- `str` –

  str

### metalink\_preferred\_protocol

```
metalink_preferred_protocol: str
```

Return the `metalink-preferred-protocol` option value.

Specify preferred protocol.

The possible values are http, https, ftp and none. Specify none to disable this feature. Default: none.

Returns:

- `str` –

  str

### metalink\_version

```
metalink_version: str
```

Return the `metalink-version` option value.

The version of the file to download.

Returns:

- `str` –

  str

### min\_split\_size

```
min_split_size: int
```

Return the `min-split-size` option value.

aria2 does not split less than 2\*SIZE byte range.

For example, let's consider downloading 20MiB file. If SIZE is 10M, aria2 can split file into 2 range \[ 0-10MiB) and \[10MiB-20MiB) and download it using 2 sources(if --split \>`= 2, of course). If SIZE is 15M, since 2*15M >` 20MiB, aria2 does not split file and download it using 1 source. You can append K or M (1K = 1024, 1M = 1024K). Possible Values: 1M -1024M Default: 20M

Returns:

- `int` –

  int

### min\_tls\_version

```
min_tls_version: str
```

Return the `min-tls-version` option value.

Specify minimum SSL/TLS version to enable.

Possible Values: SSLv3, TLSv1, TLSv1.1, TLSv1.2. Default: TLSv1.

Returns:

- `str` –

  str

### multiple\_interface

```
multiple_interface: list[str]
```

Return the `multiple-interface` option value.

Comma separated list of interfaces to bind sockets to.

Requests will be split among the interfaces to achieve link aggregation. You can specify interface name, IP address and hostname. If --interface is used, this option will be ignored. Possible Values: interface, IP address, hostname.

Returns:

- `list[str]` –

  list of str

### netrc\_path

```
netrc_path: str
```

Return the `netrc-path` option value.

Specify the path to the netrc file.

Default: $(HOME)/.netrc.

> [!NOTE]
>
> Permission of the .netrc file must be 600. Otherwise, the file will be ignored.

Returns:

- `str` –

  str

### no\_conf

```
no_conf: bool
```

Return the `no-conf` option value.

Disable loading aria2.conf file.

Returns:

- `bool` –

  bool

### no\_file\_allocation\_limit

```
no_file_allocation_limit: int
```

Return the `no-file-allocation-limit` option value.

No file allocation is made for files whose size is smaller than SIZE.

You can append K or M (1K = 1024, 1M = 1024K). Default: 5M.

Returns:

- `int` –

  int

### no\_netrc

```
no_netrc: bool
```

Return the `no-netrc` option value.

Disable netrc support.

netrc support is enabled by default.

> [!NOTE]
>
> netrc file is only read at the startup if --no-netrc is false. So if --no-netrc is true at the startup, no netrc is available throughout the session. You cannot get netrc enabled even if you send --no-netrc=false using aria2.changeGlobalOption().

Returns:

- `bool` –

  bool

### no\_proxy

```
no_proxy: str
```

Return the `no-proxy` option value.

Specify a comma separated list of host names, domains and network addresses with or without a subnet mask where no proxy should be used.

> [!NOTE]
>
> For network addresses with a subnet mask, both IPv4 and IPv6 addresses work. The current implementation does not resolve the host name in an URI to compare network addresses specified in --no-proxy. So it is only effective if URI has numeric IP addresses.

Returns:

- `str` –

  str

### on\_bt\_download\_complete

```
on_bt_download_complete: str
```

Return the `on-bt-download-complete` option value.

For BitTorrent, a command specified in --on-download-complete is called after download completed and seeding is over.

On the other hand, this option set the command to be executed after download completed but before seeding. See Event Hook for more details about COMMAND. Possible Values: /path/to/command.

Returns:

- `str` –

  str

### on\_download\_complete

```
on_download_complete: str
```

Return the `on-download-complete` option value.

Set the command to be executed after download completed.

See See Event Hook for more details about COMMAND. See also --on-download-stop option. Possible Values: /path/to/command.

Returns:

- `str` –

  str

### on\_download\_error

```
on_download_error: str
```

Return the `on-download-error` option value.

Set the command to be executed after download aborted due to error.

See Event Hook for more details about COMMAND. See also --on-download-stop option. Possible Values: /path/to/command.

Returns:

- `str` –

  str

### on\_download\_pause

```
on_download_pause: str
```

Return the `on-download-pause` option value.

Set the command to be executed after download was paused.

See Event Hook for more details about COMMAND. Possible Values: /path/to/command.

Returns:

- `str` –

  str

### on\_download\_start

```
on_download_start: str
```

Return the `on-download-start` option value.

Set the command to be executed after download got started.

See Event Hook for more details about COMMAND. Possible Values: /path/to/command.

Returns:

- `str` –

  str

### on\_download\_stop

```
on_download_stop: str
```

Return the `on-download-stop` option value.

Set the command to be executed after download stopped.

You can override the command to be executed for particular download result using --on-download-complete and --on-download-error. If they are specified, command specified in this option is not executed. See Event Hook for more details about COMMAND. Possible Values: /path/to/command.

Returns:

- `str` –

  str

### optimize\_concurrent\_downloads

```
optimize_concurrent_downloads: str
```

Return the `optimize-concurrent-downloads` option value.

Optimizes the number of concurrent downloads according to the bandwidth available (`true|false|<A>:<B>`).

aria2 uses the download speed observed in the previous downloads to adapt the number of downloads launched in parallel according to the rule N = A + B Log10(speed in Mbps). The coefficients A and B can be customized in the option arguments with A and B separated by a colon. The default values (A=5, B=25) lead to using typically 5 parallel downloads on 1Mbps networks and above 50 on 100Mbps networks. The number of parallel downloads remains constrained under the maximum defined by the --max-concurrent-downloads parameter. Default: false.

Returns:

- `str` –

  str

### out

```
out: str
```

Return the `out` option value.

The file name of the downloaded file.

It is always relative to the directory given in --dir option. When the --force-sequential option is used, this option is ignored.

> [!NOTE]
>
> You cannot specify a file name for Metalink or BitTorrent downloads. The file name specified here is only used when the URIs fed to aria2 are given on the command line directly, but not when using --input-file, --force-sequential option.
>
> ```
> aria2c -o myfile.zip "http://mirror1/file.zip" "http://mirror2/file.zip"
> ```

Returns:

- `str` –

  str

### parameterized\_uri

```
parameterized_uri: bool
```

Return the `parameterized-uri` option value.

Enable parameterized URI support.

You can specify set of parts: http://{sv1,sv2,sv3}/foo.iso. Also you can specify numeric sequences with step counter: [http://host/image\[000-100:2\].img](<http://host/image[000-100:2].img>). A step counter can be omitted. If all URIs do not point to the same file, such as the second example above, -Z option is required. Default: false.

Returns:

- `bool` –

  bool

### pause

```
pause: bool
```

Return the `pause` option value.

Pause download after added.

This option is effective only when --enable-rpc=true is given. Default: false.

Returns:

- `bool` –

  bool

### pause\_metadata

```
pause_metadata: bool
```

Return the `pause-metadata` option value.

Pause downloads created as a result of metadata download.

There are 3 types of metadata downloads in aria2: (1) downloading .torrent file. (2) downloading torrent metadata using magnet link. (3) downloading metalink file. These metadata downloads will generate downloads using their metadata. This option pauses these subsequent downloads. This option is effective only when --enable-rpc=true is given. Default: false.

Returns:

- `bool` –

  bool

### peer\_id\_prefix

```
peer_id_prefix: str
```

Return the `peer-id-prefix` option value.

Specify the prefix of peer ID.

The peer ID in BitTorrent is 20 byte length. If more than 20 bytes are specified, only first 20 bytes are used. If less than 20 bytes are specified, random byte data are added to make its length 20 bytes.

Default: A2-\\(MAJOR-\\)MINOR-$PATCH-, $MAJOR, $MINOR and $PATCH are replaced by major, minor and patch version number respectively. For instance, aria2 version 1.18.8 has prefix ID A2-1-18-8-.

Returns:

- `str` –

  str

### piece\_length

```
piece_length: str
```

Return the `piece-length` option value.

Set a piece length for HTTP/FTP downloads.

This is the boundary when aria2 splits a file. All splits occur at multiple of this length. This option will be ignored in BitTorrent downloads. It will be also ignored if Metalink file contains piece hashes. Default: 1M.

> [!NOTE]
>
> The possible use case of --piece-length option is change the request range in one HTTP pipelined request. To enable HTTP pipelining use --enable-http-pipelining.

Returns:

- `str` –

  str

### private\_key

```
private_key: str
```

Return the `private-key` option value.

Use the private key in FILE.

The private key must be decrypted and in PEM format. The behavior when encrypted one is given is undefined. See also --certificate option.

Returns:

- `str` –

  str

### proxy\_method

```
proxy_method: str
```

Return the `proxy-method` option value.

Set the method to use in proxy request.

METHOD is either get or tunnel. HTTPS downloads always use tunnel regardless of this option. Default: get

Returns:

- `str` –

  str

### quiet

```
quiet: bool
```

Return the `quiet` option value.

Make aria2 quiet (no console output).

Default: False.

Returns:

- `bool` –

  bool

### realtime\_chunk\_checksum

```
realtime_chunk_checksum: bool
```

Return the `realtime-chunk-checksum` option value.

Validate chunk of data by calculating checksum while downloading a file if chunk checksums are provided.

Default: True.

Returns:

- `bool` –

  bool

### referer

```
referer: str
```

Return the `referer` option value.

Set an http referrer (Referer).

This affects all http/https downloads. If \* is given, the download URI is also used as the referrer. This may be useful when used together with the --parameterized-uri option.

Returns:

- `str` –

  str

### remote\_time

```
remote_time: bool
```

Return the `remote-time` option value.

Retrieve timestamp of the remote file from the remote HTTP/FTP server and if it is available, apply it to the local file.

Default: False.

Returns:

- `bool` –

  bool

### remove\_control\_file

```
remove_control_file: bool
```

Return the `remove-control-file` option value.

Remove control file before download.

Using with --allow-overwrite=true, download always starts from scratch. This will be useful for users behind proxy server which disables resume.

Returns:

- `bool` –

  bool

### retry\_wait

```
retry_wait: int
```

Return the `retry-wait` option value.

Set the seconds to wait between retries.

When SEC \>\` 0, aria2 will retry downloads when the HTTP server returns a 503 response. Default: 0.

Returns:

- `int` –

  int

### reuse\_uri

```
reuse_uri: bool
```

Return the `reuse-uri` option value.

Reuse already used URIs if no unused URIs are left.

Default: True.

Returns:

- `bool` –

  bool

### rlimit\_nofile

```
rlimit_nofile: int
```

Return the `rlimit-nofile` option value.

Set the soft limit of open file descriptors.

This open will only have effect when:

a. The system supports it (posix)

b. The limit does not exceed the hard limit.

c. The specified limit is larger than the current soft limit.

This is equivalent to setting nofile via ulimit, except that it will never decrease the limit.

This option is only available on systems supporting the rlimit API.

Returns:

- `int` –

  int

### rpc\_allow\_origin\_all

```
rpc_allow_origin_all: bool
```

Return the `rpc-allow-origin-all` option value.

Add Access-Control-Allow-Origin header field with value \* to the RPC response.

Default: False.

Returns:

- `bool` –

  bool

### rpc\_certificate

```
rpc_certificate: str
```

Return the `rpc-certificate` option value.

Use the certificate in FILE for RPC server.

The certificate must be either in PKCS12 (.p12, .pfx) or in PEM format.

PKCS12 files must contain the certificate, a key and optionally a chain of additional certificates. Only PKCS12 files with a blank import password can be opened!

When using PEM, you have to specify the private key via --rpc-private-key as well. Use --rpc-secure option to enable encryption.

> [!NOTE]
>
> WinTLS does not support PEM files at the moment. Users have to use PKCS12 files.

> [!NOTE]
>
> AppleTLS users should use the KeyChain Access utility to first generate a self-signed SSL-Server certificate, e.g. using the wizard, and get the SHA-1 fingerprint from the Information dialog corresponding to that new certificate. To start aria2c with --rpc-secure use --rpc-certificate=`<SHA-1>`. Alternatively PKCS12 files are also supported. PEM files, however, are not supported.

Returns:

- `str` –

  str

### rpc\_listen\_all

```
rpc_listen_all: bool
```

Return the `rpc-listen-all` option value.

Listen incoming JSON-RPC/XML-RPC requests on all network interfaces.

If false is given, listen only on local loopback interface. Default: false.

Returns:

- `bool` –

  bool

### rpc\_listen\_port

```
rpc_listen_port: int
```

Return the `rpc-listen-port` option value.

Specify a port number for JSON-RPC/XML-RPC server to listen to.

Possible Values: 1024-65535. Default: 6800.

Returns:

- `int` –

  int

### rpc\_max\_request\_size

```
rpc_max_request_size: str
```

Return the `rpc-max-request-size` option value.

Set max size of JSON-RPC/XML-RPC request in bytes.

If aria2 detects the request is more than SIZE bytes, it drops connection. Default: 2M.

Returns:

- `str` –

  str

### rpc\_passwd

```
rpc_passwd: str
```

Return the `rpc-passwd` option value.

Set JSON-RPC/XML-RPC password.

> [!WARNING]
>
> \--rpc-passwd option will be deprecated in the future release. Migrate to --rpc-secret option as soon as possible.

Returns:

- `str` –

  str

### rpc\_private\_key

```
rpc_private_key: str
```

Return the `rpc-private-key` option value.

Use the private key in FILE for RPC server.

The private key must be decrypted and in PEM format. Use --rpc-secure option to enable encryption. See also --rpc-certificate option.

Returns:

- `str` –

  str

### rpc\_save\_upload\_metadata

```
rpc_save_upload_metadata: bool
```

Return the `rpc-save-upload-metadata` option value.

Save the uploaded torrent or metalink meta data in the directory specified by --dir option.

The file name consists of SHA-1 hash hex string of meta data plus extension. For torrent, the extension is '.torrent'. For metalink, it is '.meta4'. If false is given to this option, the downloads added by aria2.addTorrent() or aria2.addMetalink() will not be saved by --save-session option. Default: true.

Returns:

- `bool` –

  bool

### rpc\_secret

```
rpc_secret: str
```

Return the `rpc-secret` option value.

Set RPC secret authorization token.

Read RPC authorization secret token to know how this option value is used.

Returns:

- `str` –

  str

### rpc\_secure

```
rpc_secure: bool
```

Return the `rpc-secure` option value.

RPC transport will be encrypted by SSL/TLS.

The RPC clients must use https scheme to access the server. For WebSocket client, use wss scheme. Use --rpc-certificate and --rpc-private-key options to specify the server certificate and private key.

Returns:

- `bool` –

  bool

### rpc\_user

```
rpc_user: str
```

Return the `rpc-user` option value.

Set JSON-RPC/XML-RPC user.

> [!WARNING]
>
> \--rpc-user option will be deprecated in the future release. Migrate to --rpc-secret option as soon as possible.

Returns:

- `str` –

  str

### save\_cookies

```
save_cookies: str
```

Return the `save-cookies` option value.

Save Cookies to FILE in Mozilla/Firefox(1.x/2.x)/ Netscape format.

If FILE already exists, it is overwritten. Session Cookies are also saved and their expiry values are treated as 0. Possible Values: /path/to/file.

Returns:

- `str` –

  str

### save\_not\_found

```
save_not_found: bool
```

Return the `save-not-found` option value.

Save download with --save-session option even if the file was not found on the server.

This option also saves control file in that situations. Default: true.

Returns:

- `bool` –

  bool

### save\_session

```
save_session: str
```

Return the `save-session` option value.

Save error/unfinished downloads to FILE on exit.

You can pass this output file to aria2c with --input-file option on restart. If you like the output to be gzipped append a .gz extension to the file name. Please note that downloads added by aria2.addTorrent() and aria2.addMetalink() RPC method and whose meta data could not be saved as a file are not saved. Downloads removed using aria2.remove() and aria2.forceRemove() will not be saved. GID is also saved with gid, but there are some restrictions, see below.

> [!NOTE]
>
> Normally, GID of the download itself is saved. But some downloads use meta data (e.g., BitTorrent and Metalink). In this case, there are some restrictions.
>
> magnet URI, and followed by torrent download: GID of BitTorrent meta data download is saved.
>
> URI to torrent file, and followed by torrent download: GID of torrent file download is saved.
>
> URI to metalink file, and followed by file downloads described in metalink file: GID of metalink file download is saved.
>
> local torrent file: GID of torrent download is saved.
>
> local metalink file: Any meaningful GID is not saved.

Returns:

- `str` –

  str

### save\_session\_interval

```
save_session_interval: int
```

Return the `save-session-interval` option value.

Save error/unfinished downloads to a file specified by --save-session option every SEC seconds.

If 0 is given, file will be saved only when aria2 exits. Default: 0.

Returns:

- `int` –

  int

### seed\_ratio

```
seed_ratio: float
```

Return the `seed-ratio` option value.

Specify share ratio.

Seed completed torrents until share ratio reaches RATIO. You are strongly encouraged to specify equals or more than 1.0 here. Specify 0.0 if you intend to do seeding regardless of share ratio. If --seed-time option is specified along with this option, seeding ends when at least one of the conditions is satisfied. Default: 1.0.

Returns:

- `float` –

  float

### seed\_time

```
seed_time: float
```

Return the `seed-time` option value.

Specify seeding time in (fractional) minutes.

Also see the --seed-ratio option.

> [!NOTE]
>
> Specifying --seed-time=0 disables seeding after download completed.

Returns:

- `float` –

  float

### select\_file

```
select_file: str
```

Return the `select-file` option value.

Set file to download by specifying its index.

You can find the file index using the --show-files option. Multiple indexes can be specified by using ,, for example: 3,6. You can also use - to specify a range: 1-5. , and - can be used together: 1-5,8, 9. When used with the -M option, index may vary depending on the query (see --metalink-\* options).

> [!NOTE]
>
> In multi file torrent, the adjacent files specified by this option may also be downloaded. This is by design, not a bug. A single piece may include several files or part of files, and aria2 writes the piece to the appropriate files.

Returns:

- `str` –

  str

### server\_stat\_if

```
server_stat_if: str
```

Return the `server-stat-if` option value.

Specify the file name to load performance profile of the servers.

The loaded data will be used in some URI selector such as feedback. See also --uri-selector option. See Server Performance Profile subsection below for file format.

Returns:

- `str` –

  str

### server\_stat\_of

```
server_stat_of: str
```

Return the `server-stat-of` option value.

Specify the file name to which performance profile of the servers is saved.

You can load saved data using --server-stat-if option. See Server Performance Profile subsection below for file format.

Returns:

- `str` –

  str

### server\_stat\_timeout

```
server_stat_timeout: int
```

Return the `server-stat-timeout` option value.

Specifies timeout in seconds to invalidate performance profile of the servers since the last contact to them.

Default: 86400 (24hours).

Returns:

- `int` –

  int

### show\_console\_readout

```
show_console_readout: bool
```

Return the `show-console-readout` option value.

Show console readout.

Default: True.

Returns:

- `bool` –

  bool

### show\_files

```
show_files: bool
```

Return the `show-files` option value.

Print file listing of ".torrent", ".meta4" and ".metalink" file and exit.

In case of ".torrent" file, additional information (infohash, piece length, etc) is also printed.

Returns:

- `bool` –

  bool

### socket\_recv\_buffer\_size

```
socket_recv_buffer_size: int
```

Return the `socket-recv-buffer-size` option value.

Set the maximum socket receive buffer in bytes.

Specifying 0 will disable this option. This value will be set to socket file descriptor using SO\_RCVBUF socket option with setsockopt() call. Default: 0.

Returns:

- `int` –

  int

### split

```
split: int
```

Return the `split` option value.

Download a file using N connections.

If more than N URIs are given, first N URIs are used and remaining URIs are used for backup. If less than N URIs are given, those URIs are used more than once so that N connections total are made simultaneously. The number of connections to the same host is restricted by the --max-connection-per-server option. See also the --min-split-size option. Default: 5

> [!NOTE]
>
> Some Metalinks regulate the number of servers to connect. aria2 strictly respects them. This means that if Metalink defines the maxconnections attribute lower than N, then aria2 uses the value of this lower value instead of N.

Returns:

- `int` –

  int

### ssh\_host\_key\_md

```
ssh_host_key_md: str
```

Return the `ssh-host-key-md` option value.

Set checksum for SSH host public key (`<TYPE>=<DIGEST>`).

TYPE is hash type. The supported hash type is sha-1 or md5. DIGEST is hex digest. For example: sha-1=b030503d4de4539dc7885e6f0f5e256704edf4c3. This option can be used to validate server's public key when SFTP is used. If this option is not set, which is default, no validation takes place.

Returns:

- `str` –

  str

### stderr

```
stderr: bool
```

Return the `stderr` option value.

Redirect all console output that would be otherwise printed in stdout to stderr.

Default: False.

Returns:

- `bool` –

  bool

### stop

```
stop: int
```

Return the `stop` option value.

Stop application after SEC seconds has passed.

If 0 is given, this feature is disabled. Default: 0.

Returns:

- `int` –

  int

### stop\_with\_process

```
stop_with_process: int
```

Return the `stop-with-process` option value.

Stop application when process PID is not running.

This is useful if aria2 process is forked from a parent process. The parent process can fork aria2 with its own pid and when parent process exits for some reason, aria2 can detect it and shutdown itself.

Returns:

- `int` –

  int

### stream\_piece\_selector

```
stream_piece_selector: str
```

Return the `stream-piece-selector` option value.

Specify piece selection algorithm used in HTTP/FTP download.

Piece means fixed length segment which is downloaded in parallel in segmented download. If default is given, aria2 selects piece so that it reduces the number of establishing connection. This is reasonable default behavior because establishing connection is an expensive operation. If inorder is given, aria2 selects piece which has minimum index. Index=0 means first of the file. This will be useful to view movie while downloading it. --enable-http-pipelining option may be useful to reduce re-connection overhead. Please note that aria2 honors --min-split-size option, so it will be necessary to specify a reasonable value to --min-split-size option. If random is given, aria2 selects piece randomly. Like inorder, --min-split-size option is honored. If geom is given, at the beginning aria2 selects piece which has minimum index like inorder, but it exponentially increasingly keeps space from previously selected piece. This will reduce the number of establishing connection and at the same time it will download the beginning part of the file first. This will be useful to view movie while downloading it. Default: default.

Returns:

- `str` –

  str

### summary\_interval

```
summary_interval: int
```

Return the `summary-interval` option value.

Set interval in seconds to output download progress summary.

Setting 0 suppresses the output. Default: 60.

Returns:

- `int` –

  int

### timeout

```
timeout: int
```

Return the `timeout` option value.

Set timeout in seconds.

Default: 60.

Returns:

- `int` –

  int

### torrent\_file

```
torrent_file: str
```

Return the `torrent-file` option value.

The path to the ".torrent" file.

You are not required to use this option because you can specify ".torrent" files without --torrent-file.

Returns:

- `str` –

  str

### truncate\_console\_readout

```
truncate_console_readout: bool
```

Return the `truncate-console-readout` option value.

Truncate console readout to fit in a single line.

Default: True.

Returns:

- `bool` –

  bool

### uri\_selector

```
uri_selector: str
```

Return the `uri-selector` option value.

Specify URI selection algorithm.

The possible values are inorder, feedback and adaptive. If inorder is given, URI is tried in the order appeared in the URI list. If feedback is given, aria2 uses download speed observed in the previous downloads and choose fastest server in the URI list. This also effectively skips dead mirrors. The observed download speed is a part of performance profile of servers mentioned in --server-stat-of and --server-stat-if options. If adaptive is given, selects one of the best mirrors for the first and reserved connections. For supplementary ones, it returns mirrors which has not been tested yet, and if each of them has already been tested, returns mirrors which has to be tested again. Otherwise, it doesn't select anymore mirrors. Like feedback, it uses a performance profile of servers. Default: feedback.

Returns:

- `str` –

  str

### use\_head

```
use_head: bool
```

Return the `use-head` option value.

Use HEAD method for the first request to the HTTP server.

Default: False.

Returns:

- `bool` –

  bool

### user\_agent

```
user_agent: str
```

Return the `user-agent` option value.

Set user agent for HTTP(S) downloads.

Default: aria2/$VERSION, $VERSION is replaced by package version.

Returns:

- `str` –

  str

### get

```
get(
    item: str, class_: Callable | None = None
) -> OptionType
```

Get the value of an option given its name.

Parameters:

- #### **`item`**

  (`str`) –

  The name of the option (example: "input-file").
- #### **`class_`**

  (`Callable | None`, default: `None` ) –

  Pass the value through this class/function to change its type.

Returns:

- `OptionType` –

  The option value.

### get\_struct

```
get_struct() -> dict
```

Return a copy of the struct dictionary of this Options object.

Returns:

- `dict` –

  A copy of the struct dictionary.

### set

```
set(
    key: str, value: str | Path | float | bool | list[str]
) -> bool
```

Set the value of an option given its name.

Parameters:

- #### **`key`**

  (`str`) –

  The aria2 option name, using dashes (example: "max-download-limit").
- #### **`value`**

  (`str | Path | float | bool | list[str]`) –

  A string, number, or boolean. `header` and `index-out` also accept lists of strings. Booleans become `"true"` or `"false"` and numbers become strings for RPC. Filesystem options also accept `pathlib.Path` objects, which become strings.

Returns:

- `bool` –

  True if the value was successfully set, False otherwise.

Raises:

- `ValueError` –

  The name or value is invalid, or the option cannot be changed in this object's global or download scope.

## Stats

```
Stats(struct: dict)
```

This class holds information retrieved with the `get_global_stat` method of the client.

Parameters:

- ### **`struct`**

  (`dict`) –

  A dictionary Python object returned by the JSON-RPC client.

Methods:

- **`download_speed_string`** –

  Return the download speed as string.
- **`upload_speed_string`** –

  Return the upload speed as string.

Attributes:

- **`download_speed`** (`int`) –

  Overall download speed (byte/sec).
- **`num_active`** (`int`) –

  Return the number of active downloads.
- **`num_stopped`** (`int`) –

  Return the number of stopped downloads in the current session.
- **`num_stopped_total`** (`int`) –

  Return the number of stopped downloads in the current session.
- **`num_waiting`** (`int`) –

  Return the number of waiting downloads.
- **`upload_speed`** (`int`) –

  Overall upload speed (byte/sec).

### download\_speed

```
download_speed: int
```

Overall download speed (byte/sec).

Returns:

- `int` –

  The overall download speed in bytes per second.

### num\_active

```
num_active: int
```

Return the number of active downloads.

Returns:

- `int` –

  The number of active downloads.

### num\_stopped

```
num_stopped: int
```

Return the number of stopped downloads in the current session.

This value is capped by the [`--max-download-result`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.max_download_result> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">max_download_result</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option.

Returns:

- `int` –

  The number of stopped downloads in the current session (capped).

### num\_stopped\_total

```
num_stopped_total: int
```

Return the number of stopped downloads in the current session.

This value is not capped by the [`--max-download-result`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.Options.max_download_result> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-attribute\"></code>            <span class=\"doc doc-object-name doc-attribute-name\">max_download_result</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>       <small class=\"doc doc-label doc-label-writable\"><code>writable</code></small>   </span>") option.

Returns:

- `int` –

  The number of stopped downloads in the current session (not capped).

### num\_waiting

```
num_waiting: int
```

Return the number of waiting downloads.

Returns:

- `int` –

  The number of waiting downloads.

### upload\_speed

```
upload_speed: int
```

Overall upload speed (byte/sec).

Returns:

- `int` –

  The overall upload speed in bytes per second.

### download\_speed\_string

```
download_speed_string(human_readable: bool = True) -> str
```

Return the download speed as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The download speed string.

### upload\_speed\_string

```
upload_speed_string(human_readable: bool = True) -> str
```

Return the upload speed as string.

Parameters:

- #### **`human_readable`**

  (`bool`, default: `True` ) –

  Return in human readable format or not.

Returns:

- `str` –

  The upload speed string.

## add

```
add(
    api: API,
    uris: list[str] | None = None,
    from_file: str | None = None,
    options: dict | None = None,
    position: int | None = None,
) -> int
```

Add magnet subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.
- ### **`uris`**

  (`list[str] | None`, default: `None` ) –

  The URIs or file-paths to add.
- ### **`from_file`**

  (`str | None`, default: `None` ) –

  Path to the file to read uris from. Deprecated: Every URI that is a valid file-path and is not a torrent or a metalink is now read as an input file.
- ### **`options`**

  (`dict | None`, default: `None` ) –

  String of aria2c options to add to download.
- ### **`position`**

  (`int | None`, default: `None` ) –

  Position to add new download in the queue.

Returns:

- **`int`** ( `int` ) –

  0 if OK else 1.

## add\_magnets

```
add_magnets(
    api: API,
    uris: list[str] | None = None,
    from_file: str | None = None,
    options: dict | None = None,
    position: int | None = None,
) -> int
```

Add magnet subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.
- ### **`uris`**

  (`list[str] | None`, default: `None` ) –

  The URIs of the magnets.
- ### **`from_file`**

  (`str | None`, default: `None` ) –

  Path to the file to read uris from.
- ### **`options`**

  (`dict | None`, default: `None` ) –

  String of aria2c options to add to download.
- ### **`position`**

  (`int | None`, default: `None` ) –

  Position to add new download in the queue.

Returns:

- **`int`** ( `int` ) –

  Always 0.

## add\_metalinks

```
add_metalinks(
    api: API,
    metalink_files: list[str | Path] | None = None,
    from_file: str | None = None,
    options: dict | None = None,
    position: int | None = None,
) -> int
```

Add metalink subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.
- ### **`metalink_files`**

  (`list[str | Path] | None`, default: `None` ) –

  The paths to the metalink files.
- ### **`from_file`**

  (`str | None`, default: `None` ) –

  Path to the file to metalink files paths from.
- ### **`options`**

  (`dict | None`, default: `None` ) –

  String of aria2c options to add to download.
- ### **`position`**

  (`int | None`, default: `None` ) –

  Position to add new download in the queue.

Returns:

- **`int`** ( `int` ) –

  0 if OK else 1.

## add\_torrents

```
add_torrents(
    api: API,
    torrent_files: list[str | Path] | None = None,
    from_file: str | Path | None = None,
    options: dict | None = None,
    position: int | None = None,
) -> int
```

Add torrent subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.
- ### **`torrent_files`**

  (`list[str | Path] | None`, default: `None` ) –

  The paths to the torrent files.
- ### **`from_file`**

  (`str | Path | None`, default: `None` ) –

  Path to the file to read torrent files paths from.
- ### **`options`**

  (`dict | None`, default: `None` ) –

  String of aria2c options to add to download.
- ### **`position`**

  (`int | None`, default: `None` ) –

  Position to add new download in the queue.

Returns:

- **`int`** ( `int` ) –

  Always 0.

## call

```
call(api: API, method: str, params: str | list[str]) -> int
```

Call subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.
- ### **`method`**

  (`str`) –

  Name of the method to call.
- ### **`params`**

  (`str | list[str]`) –

  Parameters to use when calling method.

Returns:

- **`int`** ( `int` ) –

  Always 0.

## check\_args

```
check_args(parser: ArgumentParser, opts: Namespace) -> None
```

Additional checks for command line arguments.

Parameters:

- ### **`parser`**

  (`ArgumentParser`) –

  An argument parser.
- ### **`opts`**

  (`Namespace`) –

  Parsed options.

## enable\_logger

```
enable_logger(
    sink: str | TextIO = stderr, level: str = "WARNING"
) -> None
```

Enable the logging of messages.

Configure the `logger` variable imported from `loguru`.

Parameters:

- ### **`sink`**

  (`file`, default: `stderr` ) –

  An opened file pointer, or stream handler. Default to standard error.
- ### **`level`**

  (`str`, default: `'WARNING'` ) –

  The log level to use. Possible values are TRACE, DEBUG, INFO, WARNING, ERROR, CRITICAL. Default to WARNING.

## get\_method

```
get_method(name: str) -> str | None
```

Return the actual aria2 method name from a differently formatted name.

Parameters:

- ### **`name`**

  (`str`) –

  A method name.

Returns:

- `str | None` –

  The real method name.

## get\_parser

```
get_parser() -> ArgumentParser
```

Return a parser for the command-line options and arguments.

Returns:

- `ArgumentParser` –

  An argument parser.

## list\_downloads

```
list_downloads(
    api: API,
    patterns: list[str] | None = None,
    *,
    search_patterns: list[str] | None = None,
    filters: dict[str, object] | None = None,
    output_format: str = "name",
    sort: str | None = None,
    limit: int | None = None,
    human_readable: bool = False,
) -> int
```

Print downloads selected by exact GIDs or case-sensitive shell-style name patterns.

Search patterns are case-insensitive regular expressions combined with OR. Use `(?-i:...)` within a search pattern for case-sensitive matching. Every field filter must also match. Search criteria narrow the positional selection.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.
- ### **`patterns`**

  (`list[str] | None`, default: `None` ) –

  Select downloads matching any pattern. Omit to select all downloads.
- ### **`search_patterns`**

  (`list[str] | None`, default: `None` ) –

  Case-insensitive regular expressions to narrow the name selection. Any expression can match.
- ### **`filters`**

  (`dict[str, object] | None`, default: `None` ) –

  Exact values to match against local scalar Download properties. All fields must match.
- ### **`output_format`**

  (`str`, default: `'name'` ) –

  Use `name`, `gid`, `long`, or a Python format string with download fields.
- ### **`sort`**

  (`str | None`, default: `None` ) –

  Comma-separated field names, each optionally prefixed with `-` for descending order.
- ### **`limit`**

  (`int | None`, default: `None` ) –

  Maximum number of downloads to print after filtering and sorting. Zero prints no downloads.
- ### **`human_readable`**

  (`bool`, default: `False` ) –

  Format sizes, speeds, and ETA with human-readable units. Otherwise use bytes, bytes per second, and seconds.

Returns:

- `int` –

  Zero on success, or one for invalid search criteria, formatting, sorting, or limits.

## listen

```
listen(
    api: API,
    callbacks_module: str | Path | None = None,
    event_types: list[str] | None = None,
    timeout: int = 5,
) -> int
```

Listen subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.
- ### **`callbacks_module`**

  (`str | Path | None`, default: `None` ) –

  The path to the module to import, containing the callbacks as functions.
- ### **`event_types`**

  (`list[str] | None`, default: `None` ) –

  The event types to process.
- ### **`timeout`**

  (`int`, default: `5` ) –

  The timeout to pass to the WebSocket connection, in seconds.

Returns:

- **`int`** ( `int` ) –

  Always 0.

## load\_configuration

```
load_configuration() -> dict[str, Any]
```

Return dict from TOML formatted string or file.

Returns:

- `dict[str, Any]` –

  The dict configuration.

## main

```
main(args: list[str] | None = None) -> int
```

Run the main program.

This function is executed when you type `aria2p` or `python -m aria2p`.

Parameters:

- ### **`args`**

  (`list[str] | None`, default: `None` ) –

  Parameters passed from the command line.

Returns:

- `int` –

  An exit code.

## parse\_options\_string

```
parse_options_string(
    options_string: str | None = None,
) -> dict
```

Parse string of options.

Parameters:

- ### **`options_string`**

  (`str | None`, default: `None` ) –

  String of aria2c options.

Raises:

- `ArgumentTypeError` –

  When the options string is not correctly formatted.

Returns:

- `dict` –

  Dictionary containing aria2c options.

## pause

```
pause(
    api: API,
    gids: list[str] | None = None,
    do_all: bool = False,
    force: bool = False,
    *,
    patterns: list[str] | None = None,
    filters: dict[str, object] | None = None,
) -> int
```

Pause subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.
- ### **`gids`**

  (`list[str] | None`, default: `None` ) –

  The GIDs of the downloads to pause.
- ### **`do_all`**

  (`bool`, default: `False` ) –

  Pause all downloads if True.
- ### **`force`**

  (`bool`, default: `False` ) –

  Force pause or not (see API.pause).
- ### **`patterns`**

  (`list[str] | None`, default: `None` ) –

  Case-insensitive regular expressions to search download names.
- ### **`filters`**

  (`dict[str, object] | None`, default: `None` ) –

  Exact values to match against Download properties.

Returns:

- **`int`** ( `int` ) –

  0 if all success, 1 if one failure.

## purge

```
purge(api: API) -> int
```

Purge subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.

Returns:

- **`int`** ( `int` ) –

  0 if all success, 1 if one failure.

## remove

```
remove(
    api: API,
    gids: list[str] | None = None,
    do_all: bool = False,
    force: bool = False,
    *,
    patterns: list[str] | None = None,
    filters: dict[str, object] | None = None,
) -> int
```

Remove subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.
- ### **`gids`**

  (`list[str] | None`, default: `None` ) –

  The GIDs of the downloads to remove.
- ### **`do_all`**

  (`bool`, default: `False` ) –

  Pause all downloads if True.
- ### **`force`**

  (`bool`, default: `False` ) –

  Force pause or not (see API.remove).
- ### **`patterns`**

  (`list[str] | None`, default: `None` ) –

  Case-insensitive regular expressions to search download names.
- ### **`filters`**

  (`dict[str, object] | None`, default: `None` ) –

  Exact values to match against Download properties.

Returns:

- **`int`** ( `int` ) –

  0 if all success, 1 if one failure.

## resume

```
resume(
    api: API,
    gids: list[str] | None = None,
    do_all: bool = False,
    *,
    patterns: list[str] | None = None,
    filters: dict[str, object] | None = None,
) -> int
```

Resume subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.
- ### **`gids`**

  (`list[str] | None`, default: `None` ) –

  The GIDs of the downloads to resume.
- ### **`do_all`**

  (`bool`, default: `False` ) –

  Pause all downloads if True.
- ### **`patterns`**

  (`list[str] | None`, default: `None` ) –

  Case-insensitive regular expressions to search download names.
- ### **`filters`**

  (`dict[str, object] | None`, default: `None` ) –

  Exact values to match against Download properties.

Returns:

- **`int`** ( `int` ) –

  0 if all success, 1 if one failure.

## show

```
show(api: API) -> int
```

Show subcommand.

Deprecated. Use [`list_downloads`](<https://pawamoy.github.io/aria2p/0.13.0/reference/api/index.md#aria2p.list_downloads> "<code class=\"doc-symbol doc-symbol-heading doc-symbol-function\"></code>            <span class=\"doc doc-object-name doc-function-name\">list_downloads</span>") with `output_format="long"` and `human_readable=True` instead.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.

Returns:

- **`int`** ( `int` ) –

  Always 0.

## top

```
top(api: API) -> int
```

Top subcommand.

Parameters:

- ### **`api`**

  (`API`) –

  The API instance to use.

Returns:

- **`int`** ( `int` ) –

  Always 0.
