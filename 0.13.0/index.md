# aria2p

[![ci](<https://github.com/pawamoy/aria2p/workflows/ci/badge.svg>)](<https://github.com/pawamoy/aria2p/actions?query=workflow%3Aci>) [![documentation](<https://img.shields.io/badge/docs-zensical-FF9100.svg?style=flat>)](<https://pawamoy.github.io/aria2p/>) [![pypi version](<https://img.shields.io/pypi/v/aria2p.svg>)](<https://pypi.org/project/aria2p/>)

Command-line tool and Python library to interact with an [`aria2c`](<https://github.com/aria2/aria2>) daemon process through JSON-RPC.

![demo](<https://user-images.githubusercontent.com/3999221/72664104-41658180-39fa-11ea-838e-022ed29d8c0b.gif>)

To avoid confusion:

- [*aria2*](<https://github.com/aria2/aria2>) is a lightweight multi-protocol & multi-source, cross platform download utility operated in command-line. It supports HTTP/HTTPS, FTP, SFTP, BitTorrent and Metalink.
- `aria2c` is the name of the command-line executable provided by *aria2*. It can act as a daemon.
- `aria2p` (`p` for Python) is a command-line client that can interact with an `aria2c` daemon. It is not an official client. There are other Python packages allowing you to interact with an `aria2c` daemon. These other packages do not offer enough usability (in my opinion), this is why I'm developing `aria2p`.

**Purpose**: `aria2c` can run in the foreground, for one-time downloads, or in the background, as a daemon. This is where `aria2p` intervenes: when an instance of `aria2c` is running in the background, `aria2p` will be able to communicate with it to add downloads to the queue, remove, pause or resume them, etc.

In order for `aria2p` to be able to communicate with the `aria2c` process, RPC mode must be enabled with the `--enable-rpc` option of `aria2c`. RPC stands for [Remote Procedure Call](<https://en.wikipedia.org/wiki/Remote_procedure_call>). Although `aria2c` supports both JSON-RPC and XML-RPC protocols, `aria2p` **works with JSON only** (not XML). More information about how to configure `aria2c` to run as a daemon with RPC mode enabled can be found in the [Configuration section](<https://pawamoy.github.io/aria2p/configuration/>) of the documentation.

**Table of contents**

- [Requirements](<#requirements>)
- [Installation](<#installation>)
- [Usage as a library](<#usage-as-a-library>)
- [Usage on the command line](<#usage-command-line>)
- [Troubleshoot](<#troubleshoot>)
- [Support](<#support>)

## Requirements

[*aria2*](<https://github.com/aria2/aria2>) must be installed. On systems with `apt-get`:

```
sudo apt-get install aria2
```

[*aria2*](<https://github.com/aria2/aria2>) is also available on `conda-forge`:

```
conda install -c conda-forge aria2
```

## Installation

```
python3.6 -m pip install aria2p[tui]
```

With [`uv`](<https://docs.astral.sh/uv/>):

```
uv tool install aria2p[tui]
```

The `tui` extra is needed for the interactive interface. If you don't need the interface (for example when you are writing a Python package with a dependency to aria2p), simply install `aria2p` without any extra.

## Usage (as a library)

**This library is still a work in progress. More examples will be added later. In the meantime, you can read the [Reference section](<https://pawamoy.github.io/aria2p/reference/aria2p/>) on the official documentation.**

```
import aria2p

# initialization, these are the default values
aria2 = aria2p.API(
    aria2p.Client(
        host="http://localhost",
        port=6800,
        secret=""
    )
)

# list downloads
downloads = aria2.get_downloads()

for download in downloads:
    print(download.name, download.download_speed)

# add downloads
magnet_uri = "magnet:?xt=urn:..."

download = aria2.add_magnet(magnet_uri)
```

## Usage (command-line)

```
usage: aria2p [GLOBAL_OPTS...] COMMAND [COMMAND_OPTS...]

Command-line tool and Python library to interact with an `aria2c` daemon
process through JSON-RPC.

Global options:
  -h, --help            Show this help message and exit. Commands also accept
                        the -h/--help option.
  -p PORT, --port PORT  Port to use to connect to the remote server.
  -H HOST, --host HOST  Host address for the remote server.
  --path PATH          JSON-RPC path for the remote server. Use / for the
                        server root. Default: /jsonrpc.
  -s SECRET, --secret SECRET
                        Secret token to use to connect to the remote server.
  -L {TRACE,DEBUG,INFO,SUCCESS,WARNING,ERROR,CRITICAL}, --log-level {TRACE,DEBUG,INFO,SUCCESS,WARNING,ERROR,CRITICAL}
                        Log level to use
  -P LOG_PATH, --log-path LOG_PATH
                        Log path to use. Can be a directory or a file.
  -T CLIENT_TIMEOUT, --client-timeout CLIENT_TIMEOUT
                        Timeout in seconds for requests to the remote server.
                        Floats supported. Default: 60.0.

Commands:

    add                 Add downloads with URIs/Magnets/torrents/Metalinks.
    add-magnets (add-magnet)
                        Add downloads with Magnet URIs.
    add-metalinks (add-metalink)
                        Add downloads with Metalink files.
    add-torrents (add-torrent)
                        Add downloads with torrent files.
    autopurge (autoclear)
                        Automatically purge completed/removed/failed
                        downloads.
    call                Call a remote method through the JSON-RPC client.
    pause (stop)        Pause downloads.
    remove (rm, del, delete)
                        Remove downloads.
    resume (start)      Resume downloads.
    show                Show the download progression (deprecated; use 'list -l -H' instead).
    list                List downloads by GID or shell-style name patterns.
    top                 Launch the top-like interactive interface.
    listen              Listen to notifications.
```

Calling `aria2p` without any arguments will by default call the `top` command, which is a console interactive interface.

Commands:

- [`add`](<#add>)
- [`add-magnets`](<#add-magnets>)
- [`add-metalinks`](<#add-metalinks>)
- [`add-torrents`](<#add-torrents>)
- [`autopurge`](<#autopurge>)
- [`call`](<#call>)
- [`listen`](<#listen>)
- [`list`](<#list>)
- [`pause`](<#pause>)
- [`remove`](<#remove>)
- [`resume`](<#resume>)
- [`show`](<#show>)
- [`top`](<#top>)

---

### `add`

```
usage: aria2p add [-h] [-f FROM_FILE] [uris [uris ...]]

Add downloads with URIs/Magnets/torrents/Metalinks.

positional arguments:
  uris                  The URIs/file-paths to add.

optional arguments:
  -h, --help            Show this help message and exit.
  -f FROM_FILE, --from-file FROM_FILE
                        Load URIs from a file.
```

---

### `add-magnets`

```
usage: aria2p add-magnets [-h] [-f FROM_FILE] [uris [uris ...]]

Add downloads with Magnet URIs.

positional arguments:
  uris                  The magnet URIs to add.

optional arguments:
  -h, --help            Show this help message and exit.
  -f FROM_FILE, --from-file FROM_FILE
                        Load URIs from a file.
```

---

### `add-metalinks`

```
usage: aria2p add-metalinks [-h] [-f FROM_FILE]
                            [metalink_files [metalink_files ...]]

Add downloads with Metalink files.

positional arguments:
  metalink_files        The paths to the metalink files.

optional arguments:
  -h, --help            Show this help message and exit.
  -f FROM_FILE, --from-file FROM_FILE
                        Load file paths from a file.
```

---

### `add-torrents`

```
usage: aria2p add-torrents [-h] [-f FROM_FILE]
                           [torrent_files [torrent_files ...]]

Add downloads with torrent files.

positional arguments:
  torrent_files         The paths to the torrent files.

optional arguments:
  -h, --help            Show this help message and exit.
  -f FROM_FILE, --from-file FROM_FILE
                        Load file paths from a file.
```

---

### `autopurge`

```
usage: aria2p autopurge [-h]

Automatically purge completed/removed/failed downloads.

optional arguments:
  -h, --help  Show this help message and exit.
```

---

### `call`

```
usage: aria2p call [-h] [-P PARAMS [PARAMS ...] | -J PARAMS] method

Call a remote method through the JSON-RPC client.

positional arguments:
  method                The method to call (case insensitive). Dashes and
                        underscores will be removed so you can use as many as
                        you want, or none. Prefixes like 'aria2.' or 'system.'
                        are also optional.

optional arguments:
  -h, --help            Show this help message and exit.
  -P PARAMS [PARAMS ...], --params-list PARAMS [PARAMS ...]
                        Parameters as a list of strings.
  -J PARAMS, --json-params PARAMS
                        Parameters as a JSON string. You should always wrap it
                        at least once in an array '[]'.
```

As explained in the help text, the `method` can be the exact method name, or just the name without the prefix. It is case-insensitive, and dashes and underscores will be removed.

The following are all equivalent: - `aria2.addUri` - `aria2.adduri` - `addUri` - `ADDURI` - `aria2.ADD-URI` - `add_uri` - `A-d_D-u_R-i` (yes it's valid) - `A---R---I---A---2.a__d__d__u__r__i` (I think you got it) - and even more ugly forms...

#### Examples

List all available methods. *This example uses [`jq`](<https://github.com/stedolan/jq>).*

```
$ aria2p call listmethods | jq
[
  "aria2.addUri",
  "aria2.addTorrent",
  "aria2.getPeers",
  "aria2.addMetalink",
  "aria2.remove",
  "aria2.pause",
  "aria2.forcePause",
  "aria2.pauseAll",
  "aria2.forcePauseAll",
  "aria2.unpause",
  "aria2.unpauseAll",
  "aria2.forceRemove",
  "aria2.changePosition",
  "aria2.tellStatus",
  "aria2.getUris",
  "aria2.getFiles",
  "aria2.getServers",
  "aria2.tellActive",
  "aria2.tellWaiting",
  "aria2.tellStopped",
  "aria2.getOption",
  "aria2.changeUri",
  "aria2.changeOption",
  "aria2.getGlobalOption",
  "aria2.changeGlobalOption",
  "aria2.purgeDownloadResult",
  "aria2.removeDownloadResult",
  "aria2.getVersion",
  "aria2.getSessionInfo",
  "aria2.shutdown",
  "aria2.forceShutdown",
  "aria2.getGlobalStat",
  "aria2.saveSession",
  "system.multicall",
  "system.listMethods",
  "system.listNotifications"
]
```

List the GIDs (identifiers) of all active downloads. *Note that we must give the parameters as a JSON string.*

```
$ aria2p call tellactive -J '[["gid"]]'
[{"gid": "b686cad55029d4df"}, {"gid": "4b39a1ad8fd94e26"}, {"gid": "9d331cc4b287e5df"}, {"gid": "8c9de0df753a5195"}]
```

Pause a download using its GID. *Note that when a single string argument is required, it can be passed directly with `-P`.*

```
$ aria2p call pause -P b686cad55029d4df
"b686cad55029d4df"
```

Add a download using magnet URIs. *This example uses `jq -r` to remove the quotation marks around the result.*

```
$ aria2p call adduri -J '[["magnet:?xt=urn:..."]]' | jq -r
4b39a1ad8fd94e26f
```

Purge download results (remove completed downloads from the list).

```
$ aria2p call purge_download_result
"OK"
```

---

### `listen`

```
usage: aria2p listen [-h] [-c CALLBACKS_MODULE] [-t TIMEOUT]
                     [event_types [event_types ...]]

Listen to notifications.

positional arguments:
  event_types           The types of notifications to process: start, pause,
                        stop, error, complete or btcomplete. Example: aria2p
                        listen error btcomplete. Useful if you want to spawn
                        multiple specialized aria2p listener, for example one
                        for each type of notification, but still want to use
                        only one callback file.

optional arguments:
  -h, --help            Show this help message and exit.
  -c CALLBACKS_MODULE, --callbacks-module CALLBACKS_MODULE
                        Path to the Python module defining your notifications
                        callbacks.
  -t TIMEOUT, --timeout TIMEOUT
                        Timeout in seconds to use when waiting for data over
                        the WebSocket at each iteration. Use small values for
                        faster reactivity when stopping to listen.
```

---

### `pause`

```
usage: aria2p pause [-h] [-a] [-f] [gids [gids ...]]

Pause downloads.

positional arguments:
  gids         The GIDs of the downloads to pause.

optional arguments:
  -h, --help   Show this help message and exit.
  -a, --all    Pause all the downloads.
  -f, --force  Pause without contacting servers first.
```

---

### `remove`

```
usage: aria2p remove [-h] [-a] [-f] [gids [gids ...]]

Remove downloads.

positional arguments:
  gids         The GIDs of the downloads to remove.

optional arguments:
  -h, --help   Show this help message and exit.
  -a, --all    Remove all the downloads.
  -f, --force  Remove without contacting servers first.
```

---

### `resume`

```
usage: aria2p resume [-h] [-a] [gids [gids ...]]

Resume downloads.

positional arguments:
  gids        The GIDs of the downloads to resume.

optional arguments:
  -h, --help  Show this help message and exit.
  -a, --all   Resume all the downloads.
```

---

### `list`

Use `aria2p list` to print download names. Supply exact GIDs or quoted shell-style name patterns to select downloads:

```
aria2p list '*.iso'
aria2p list -l -H
aria2p list --pattern linux --filter status=paused
aria2p list --pattern '\.iso$' --sort=name --limit 10
```

Use `--pattern` for case-insensitive Python regular expressions and `--filter FIELD=VALUE` for exact field matches. Use `(?-i:...)` within a regex for case-sensitive matching. Repeated patterns use OR; every field filter must also match. Search options narrow the positional selection before sorting and limiting the results. See [Selecting downloads](<https://pawamoy.github.io/aria2p/0.13.0/docs/usage/index.md#selecting-downloads>) for supported fields and examples.

---

### `show`

Deprecated and scheduled for removal in version 2. Use `aria2p list -l -H` for the same table output.

```
usage: aria2p show [-h]

Show the download progression (deprecated; use 'list -l -H' instead).

optional arguments:
  -h, --help  Show this help message and exit.
```

---

### `top`

```
usage: aria2p top [-h]

Launch the top-like interactive interface.

optional arguments:
  -h, --help  Show this help message and exit.
```

## Troubleshooting

- Error outputs like below when using `aria2p` as a Python library:

```
requests.exceptions.ConnectionError: HTTPConnectionPool(host='localhost', port=6800): Max retries exceeded with url: /jsonrpc (Caused by NewConnectionError('<urllib3.connection.HTTPConnection object at 0x1115b1908>: Failed to establish a new connection: [Errno 61] Connection refused',))
```

Solution: `aria2c` needs to be up and running first.

## Support

To support me as an open-source software author, consider donating or be a supporter through one of the following platforms

- [GitHub](<https://github.com/sponsors/pawamoy>)
- [Ko-fi](<https://www.ko-fi.com/pawamoy>)
- [Liberapay](<https://liberapay.com/pawamoy/>)
- [Patreon](<https://www.patreon.com/pawamoy>)
- [Paypal](<https://www.paypal.me/pawamoy>)

Thank you!

## Sponsors

**Bronze sponsors**

[![Nixtla](<https://www.nixtla.io/img/logo/full-black.svg>)](<https://www.nixtla.io/>)

---

[![tiangolo](<https://avatars.githubusercontent.com/u/1326112?u=cb5d06e73a9e1998141b1641aa88e443c6717651&v=4>)](<https://github.com/tiangolo>) [![kolenaIO](<https://avatars.githubusercontent.com/u/77010818?v=4>)](<https://github.com/kolenaIO>) [![rstudio-sponsorship](<https://avatars.githubusercontent.com/u/58949051?u=0c471515dd18111be30dfb7669ed5e778970959b&v=4>)](<https://github.com/rstudio-sponsorship>) [![BenHammersley](<https://avatars.githubusercontent.com/u/99436?u=4499a7b507541045222ee28ae122dbe3c8d08ab5&v=4>)](<https://github.com/BenHammersley>) [![samuelcolvin](<https://avatars.githubusercontent.com/u/4039449?u=42eb3b833047c8c4b4f647a031eaef148c16d93f&v=4>)](<https://github.com/samuelcolvin>) [![machow](<https://avatars.githubusercontent.com/u/2574498?u=c41e3d2f758a05102d8075e38d67b9c17d4189d7&v=4>)](<https://github.com/machow>) [![analog-cbarber](<https://avatars.githubusercontent.com/u/7408243?u=fe0e7bf2882d1c9c901a341c2502e1518466527a&v=4>)](<https://github.com/analog-cbarber>) [![trevorWieland](<https://avatars.githubusercontent.com/u/28811461?u=74cc0e3756c1d4e3d66b5c396e1d131ea8a10472&v=4>)](<https://github.com/trevorWieland>) [![femtomc](<https://avatars.githubusercontent.com/u/34410036?u=f13a71daf2a9f0d2da189beaa94250daa629e2d8&v=4>)](<https://github.com/femtomc>) [![butterlyn](<https://avatars.githubusercontent.com/u/53323535?v=4>)](<https://github.com/butterlyn>) [![livingbio](<https://avatars.githubusercontent.com/u/10329983?v=4>)](<https://github.com/livingbio>) [![NemetschekAllplan](<https://avatars.githubusercontent.com/u/912034?v=4>)](<https://github.com/NemetschekAllplan>) [![15r10nk](<https://avatars.githubusercontent.com/u/44680962?u=f04826446ff165742efa81e314bd03bf1724d50e&v=4>)](<https://github.com/15r10nk>) [![rodolphebarbanneau](<https://avatars.githubusercontent.com/u/46493454?u=6c405452a40c231cdf0b68e97544e07ee956a733&v=4>)](<https://github.com/rodolphebarbanneau>) [![RapidataAI](<https://avatars.githubusercontent.com/u/104209891?v=4>)](<https://github.com/RapidataAI>) [![theSymbolSyndicate](<https://avatars.githubusercontent.com/u/111542255?v=4>)](<https://github.com/theSymbolSyndicate>) [![cmarqu](<https://avatars.githubusercontent.com/u/360986?v=4>)](<https://github.com/cmarqu>) [![ChargeStorm](<https://avatars.githubusercontent.com/u/26000165?v=4>)](<https://github.com/ChargeStorm>) [![charmed-kubernetes](<https://github.com/charmed-kubernetes.png>)](<https://github.com/charmed-kubernetes>) [![canonical](<https://github.com/canonical.png>)](<https://github.com/canonical>) [![roboflow](<https://avatars.githubusercontent.com/u/53104118?v=4>)](<https://github.com/roboflow>) [![Cusp-AI](<https://avatars.githubusercontent.com/u/178170649?v=4>)](<https://github.com/Cusp-AI>) [![ofek](<https://avatars.githubusercontent.com/u/9677399?u=386c330f212ce467ce7119d9615c75d0e9b9f1ce&v=4>)](<https://github.com/ofek>) [![activeloopai](<https://avatars.githubusercontent.com/u/34816118?v=4>)](<https://github.com/activeloopai>) [![MarcoGorelli](<https://avatars.githubusercontent.com/u/33491632?u=7de3a749cac76a60baca9777baf71d043a4f884d&v=4>)](<https://github.com/MarcoGorelli>) [![ssbarnea](<https://avatars.githubusercontent.com/u/102495?u=c7bd9ddf127785286fc939dd18cb02db0a453bce&v=4>)](<https://github.com/ssbarnea>) [![ramnes](<https://avatars.githubusercontent.com/u/835072?u=3fca03c3ba0051e2eb652b1def2188a94d1e1dc2&v=4>)](<https://github.com/ramnes>) [![getsentry](<https://github.com/getsentry.png>)](<https://github.com/getsentry>) [![tlambert03](<https://avatars.githubusercontent.com/u/1609449?u=922abf0524b47739b37095e553c99488814b05db&v=4>)](<https://github.com/tlambert03>) [![EricJayHartman](<https://avatars.githubusercontent.com/u/9259499?u=7e58cc7ec0cd3e85b27aec33656aa0f6612706dd&v=4>)](<https://github.com/EricJayHartman>) [![square](<https://github.com/square.png>)](<https://github.com/square>) [![blakeNaccarato](<https://avatars.githubusercontent.com/u/20692450?u=bb919218be30cfa994514f4cf39bb2f7cf952df4&v=4>)](<https://github.com/blakeNaccarato>) [![block](<https://github.com/block.png>)](<https://github.com/block>) [![doublegate](<https://github.com/doublegate.png>)](<https://github.com/doublegate>) [![tiendil](<https://github.com/tiendil.png>)](<https://github.com/tiendil>) [![bsoyka](<https://github.com/bsoyka.png>)](<https://github.com/bsoyka>)

And 4 more private sponsors.

### Past sponsors

[![pydantic](<https://avatars.githubusercontent.com/u/110818415?v=4>)](<https://github.com/pydantic>) [![Quansight-Labs](<https://avatars.githubusercontent.com/u/42948208?v=4>)](<https://github.com/Quansight-Labs>) [![squidfunk](<https://avatars.githubusercontent.com/u/932156?u=0253600adee0250b25f0cca6681da25e839197b3&v=4>)](<https://github.com/squidfunk>) [![logfire](<https://avatars.githubusercontent.com/u/54740855?v=4>)](<https://github.com/logfire>) [![siemens](<https://avatars.githubusercontent.com/u/624020?v=4>)](<https://github.com/siemens>) [![github](<https://avatars.githubusercontent.com/u/9919?v=4>)](<https://github.com/github>) [![schlich](<https://avatars.githubusercontent.com/u/21191435?u=6f1240adb68f21614d809ae52d66509f46b1e877&v=4>)](<https://github.com/schlich>) [![strawberry-graphql](<https://avatars.githubusercontent.com/u/48071860?v=4>)](<https://github.com/strawberry-graphql>) [![willmcgugan](<https://avatars.githubusercontent.com/u/554369?u=1c943ad52c5b7eb8b04a217c69c1f43eeb7c915c&v=4>)](<https://github.com/willmcgugan>) [![medecau](<https://avatars.githubusercontent.com/u/59870?u=f9341c95adaba780828162fd4c7442357ecfcefa&v=4>)](<https://github.com/medecau>) [![okio-ai](<https://avatars.githubusercontent.com/u/126168518?v=4>)](<https://github.com/okio-ai>) [![laenan8466](<https://avatars.githubusercontent.com/u/21331242?v=4>)](<https://github.com/laenan8466>) [![OdinManiac](<https://avatars.githubusercontent.com/u/22727172?u=36ab20970f7f52ae8e7eb67b7fcf491fee01ac22&v=4>)](<https://github.com/OdinManiac>) [![cmclaughlin](<https://avatars.githubusercontent.com/u/1061109?u=ddf6eec0edd2d11c980f8c3aa96e3d044d4e0468&v=4>)](<https://github.com/cmclaughlin>) [![blaisep](<https://avatars.githubusercontent.com/u/254456?u=97d584b7c0a6faf583aa59975df4f993f671d121&v=4>)](<https://github.com/blaisep>) [![cdwilson](<https://avatars.githubusercontent.com/u/14631?v=4>)](<https://github.com/cdwilson>) [![Alphadelta14](<https://avatars.githubusercontent.com/u/480845?u=31105ab93bb57b93246c9f34a7cb5b7206cc3753&v=4>)](<https://github.com/Alphadelta14>) [![leodevian](<https://avatars.githubusercontent.com/u/167141781?v=4>)](<https://github.com/leodevian>) [![lovelydinosaur](<https://avatars.githubusercontent.com/u/647359?u=e576143c4bc15fc44c9bf42f04ff92f4fdc5955f&v=4>)](<https://github.com/lovelydinosaur>) [![wrath-codes](<https://avatars.githubusercontent.com/u/90050913?u=bef82e844613b6ccb314960aea632482e7726e80&v=4>)](<https://github.com/wrath-codes>) [![wu-vincent](<https://avatars.githubusercontent.com/u/8433134?u=6c5797ac4f8b471c720bdc5567ead61a29c4f4f6&v=4>)](<https://github.com/wu-vincent>) [![NyckelAI](<https://avatars.githubusercontent.com/u/78180924?v=4>)](<https://github.com/NyckelAI>) [![matankley](<https://avatars.githubusercontent.com/u/69151308?u=1e60a6427a3d3a3deb34b2f558c8baa42b1a8d68&v=4>)](<https://github.com/matankley>) [![axgkl](<https://avatars.githubusercontent.com/u/9989548?u=72369271dc6c959ac4b6fa433b12184a852a750f&v=4>)](<https://github.com/axgkl>) [![SuperCowPowers](<https://avatars.githubusercontent.com/u/6900187?v=4>)](<https://github.com/SuperCowPowers>) [![ipseitas](<https://avatars.githubusercontent.com/u/171422617?u=3d2af8f411cd195660140279be305d22b7980243&v=4>)](<https://github.com/ipseitas>) [![plotly](<https://avatars.githubusercontent.com/u/5997976?v=4>)](<https://github.com/plotly>) [![cs01](<https://avatars.githubusercontent.com/u/5715368?u=fa936e2b6e847041f343c83d2a7617c94ddc14c7&v=4>)](<https://github.com/cs01>) [![KC3ZVD](<https://avatars.githubusercontent.com/u/182820472?v=4>)](<https://github.com/KC3ZVD>) [![loopj](<https://avatars.githubusercontent.com/u/104009?u=da80977f49379090c2cc4fc906e8b2bae8442475&v=4>)](<https://github.com/loopj>) [![mmacy](<https://avatars.githubusercontent.com/u/13394541?u=249831ba65120ef578c4c94749a08830d4eece5e&v=4>)](<https://github.com/mmacy>) [![chrieke](<https://avatars.githubusercontent.com/u/12833517?u=83e50879588e6ee792bd4783cd12b89bbcbe2c0b&v=4>)](<https://github.com/chrieke>) [![squashed-migrations](<https://avatars.githubusercontent.com/u/78602249?v=4>)](<https://github.com/squashed-migrations>) [![patrick91](<https://avatars.githubusercontent.com/u/667029?u=e35958a75ac1f99c81b4bc99e22db8cd665ae7f0&v=4>)](<https://github.com/patrick91>) [![Investigamer](<https://avatars.githubusercontent.com/u/92750180?u=3fbd2ac0f30e2e27f36a02c82bc9b70594db5741&v=4>)](<https://github.com/Investigamer>) [![PGijsbers](<https://avatars.githubusercontent.com/u/15890747?u=196ad33413bb6ac3f04a1e0c51a3afd57ff625d1&v=4>)](<https://github.com/PGijsbers>) [![ma7dev](<https://avatars.githubusercontent.com/u/17136125?u=2612961eeb65d8d06125af49b27ee191a2c03d26&v=4>)](<https://github.com/ma7dev>) [![EvieePy](<https://avatars.githubusercontent.com/u/29671945?u=d4e0dbe6baacabc42d08c8d53a85b0ac0f15fb65&v=4>)](<https://github.com/EvieePy>) [![RafaelWO](<https://avatars.githubusercontent.com/u/38643099?u=56c676f024667ee416dc8b1cdf0c2611b9dc994f&v=4>)](<https://github.com/RafaelWO>) [![gamer-6969](<https://avatars.githubusercontent.com/u/78274246?v=4>)](<https://github.com/gamer-6969>) [![jonghwanhyeon](<https://avatars.githubusercontent.com/u/1588996?u=dc49a5d887be7132111b6ca3d847eff0c4c05e8a&v=4>)](<https://github.com/jonghwanhyeon>) [![karolzlot](<https://avatars.githubusercontent.com/u/11590960?v=4>)](<https://github.com/karolzlot>) [![KyleKing](<https://avatars.githubusercontent.com/u/3784339?u=59f8cc4f32bd1a7975775b985e3bee10bfc009d4&v=4>)](<https://github.com/KyleKing>) [![mqje](<https://avatars.githubusercontent.com/u/26004843?v=4>)](<https://github.com/mqje>) [![tarsil](<https://avatars.githubusercontent.com/u/11027931?u=854cfdb91508a0663fea4dfddefa31a451cac2aa&v=4>)](<https://github.com/tarsil>) [![Mai0313](<https://avatars.githubusercontent.com/u/21039366?u=289566de49000eb197676adebe4a8d49a3d2b29b&v=4>)](<https://github.com/Mai0313>) [![EdDanileyko](<https://avatars.githubusercontent.com/u/22099635?u=4adcc37fa34581a147ea00036201850ebf2a7ad6&v=4>)](<https://github.com/EdDanileyko>) [![yourkin](<https://avatars.githubusercontent.com/u/178984?u=b43a7e5f8818f7d9083d3b110118d9c27d48a794&v=4>)](<https://github.com/yourkin>) [![bskinn](<https://github.com/bskinn.png>)](<https://github.com/bskinn>) [![mega-jpg](<https://github.com/mega-jpg.png>)](<https://github.com/mega-jpg>) [![niccokunzmann](<https://github.com/niccokunzmann.png>)](<https://github.com/niccokunzmann>) [![vinogradovkonst](<https://github.com/vinogradovkonst.png>)](<https://github.com/vinogradovkonst>) [![ragingenby](<https://github.com/ragingenby.png>)](<https://github.com/ragingenby>) [![ozeranskii](<https://github.com/ozeranskii.png>)](<https://github.com/ozeranskii>) [![xerrion](<https://github.com/xerrion.png>)](<https://github.com/xerrion>) [![dabrowski-adam](<https://github.com/dabrowski-adam.png>)](<https://github.com/dabrowski-adam>) [![matias-ceau](<https://github.com/matias-ceau.png>)](<https://github.com/matias-ceau>) [![brittek](<https://github.com/brittek.png>)](<https://github.com/brittek>) [![carterperez-dev](<https://github.com/carterperez-dev.png>)](<https://github.com/carterperez-dev>) [![Kaveesha-Induwara](<https://avatars.githubusercontent.com/u/72741520?u=a96adc5e2a5b9b4b8800bb707f10ae5f2a9b7c4a&v=4>)](<https://github.com/Kaveesha-Induwara>)

And 22 more private sponsors.

*All my sponsors are displayed here. Their interest in this specific project may vary.*
