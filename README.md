<!--
IMPORTANT: This file is generated from the template at 'scripts/templates/README.md'.
           Please update the template instead of this file.
-->

# aria2p
[![ci](https://github.com/pawamoy/aria2p/workflows/ci/badge.svg)](https://github.com/pawamoy/aria2p/actions?query=workflow%3Aci)
[![documentation](https://img.shields.io/badge/docs-zensical-FF9100.svg?style=flat)](https://pawamoy.github.io/aria2p/)
[![pypi version](https://img.shields.io/pypi/v/aria2p.svg)](https://pypi.org/project/aria2p/)

Command-line tool and Python library to interact with an [`aria2c`][1] daemon process through JSON-RPC.

![demo](https://user-images.githubusercontent.com/3999221/72664104-41658180-39fa-11ea-838e-022ed29d8c0b.gif)

To avoid confusion:

- [*aria2*][1] is a lightweight multi-protocol & multi-source, cross platform download utility operated in command-line.
It supports HTTP/HTTPS, FTP, SFTP, BitTorrent and Metalink.
- `aria2c` is the name of the command-line executable provided by *aria2*. It can act as a daemon.
- `aria2p` (`p` for Python) is a command-line client that can interact with an `aria2c` daemon.
  It is not an official client. There are other Python packages allowing you to interact with an `aria2c` daemon.
  These other packages do not offer enough usability (in my opinion), this is why I'm developing `aria2p`.

**Purpose**: `aria2c` can run in the foreground, for one-time downloads, or in the background, as a daemon.
This is where `aria2p` intervenes: when an instance of `aria2c` is running in the background,
`aria2p` will be able to communicate with it to add downloads to the queue, remove, pause or resume them, etc.

In order for `aria2p` to be able to communicate with the `aria2c` process, RPC mode must be enabled
with the `--enable-rpc` option of `aria2c`. RPC stands for [Remote Procedure Call][2].
Although `aria2c` supports both JSON-RPC and XML-RPC protocols, `aria2p` **works with JSON only** (not XML).
More information about how to configure `aria2c` to run as a daemon with RPC mode enabled
can be found in the [Configuration section][conf doc] of the documentation.

[conf doc]: https://pawamoy.github.io/aria2p/configuration/

**Table of contents**

- [Requirements](#requirements)
- [Installation](#installation)
- [Usage as a library](#usage-as-a-library)
- [Usage on the command line](#usage-command-line)
- [Troubleshoot](#troubleshoot)
- [Support](#support)

## Requirements

[*aria2*][1] must be installed. On systems with `apt-get`:

```bash
sudo apt-get install aria2
```

[*aria2*][1] is also available on `conda-forge`:

```bash
conda install -c conda-forge aria2
```

[1]: https://github.com/aria2/aria2
[2]: https://en.wikipedia.org/wiki/Remote_procedure_call

## Installation

```bash
python3.6 -m pip install aria2p[tui]
```

With [`uv`](https://docs.astral.sh/uv/):

```bash
uv tool install aria2p[tui]
```

The `tui` extra is needed for the interactive interface. If you don't need the interface (for example when you are
writing a Python package with a dependency to aria2p), simply install `aria2p` without any extra.

## Usage (as a library)

**This library is still a work in progress. More examples will be added later.
In the meantime, you can read the [Reference section](https://pawamoy.github.io/aria2p/reference/aria2p/) on the official documentation.**

```python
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

Calling `aria2p` without any arguments will by default call the `top` command,
which is a console interactive interface.

Commands:


- [`add`](#add)
- [`add-magnets`](#add-magnets)
- [`add-metalinks`](#add-metalinks)
- [`add-torrents`](#add-torrents)
- [`autopurge`](#autopurge)
- [`call`](#call)
- [`listen`](#listen)
- [`list`](#list)
- [`pause`](#pause)
- [`remove`](#remove)
- [`resume`](#resume)
- [`show`](#show)
- [`top`](#top)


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

As explained in the help text,
the `method` can be the exact method name,
or just the name without the prefix.
It is case-insensitive, and dashes and underscores will be removed.

The following are all equivalent:
- `aria2.addUri`
- `aria2.adduri`
- `addUri`
- `ADDURI`
- `aria2.ADD-URI`
- `add_uri`
- `A-d_D-u_R-i` (yes it's valid)
- `A---R---I---A---2.a__d__d__u__r__i` (I think you got it)
- and even more ugly forms...

#### Examples
List all available methods.
*This example uses [`jq`](https://github.com/stedolan/jq).*
```console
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

List the GIDs (identifiers) of all active downloads.
*Note that we must give the parameters as a JSON string.*
```console
$ aria2p call tellactive -J '[["gid"]]'
[{"gid": "b686cad55029d4df"}, {"gid": "4b39a1ad8fd94e26"}, {"gid": "9d331cc4b287e5df"}, {"gid": "8c9de0df753a5195"}]
```

Pause a download using its GID.
*Note that when a single string argument is required, it can be passed directly with `-P`.*
```console
$ aria2p call pause -P b686cad55029d4df
"b686cad55029d4df"
```

Add a download using magnet URIs.
*This example uses `jq -r` to remove the quotation marks around the result.*
```console
$ aria2p call adduri -J '[["magnet:?xt=urn:..."]]' | jq -r
4b39a1ad8fd94e26f
```

Purge download results (remove completed downloads from the list).
```console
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

```bash
aria2p list '*.iso'
aria2p list -l -H
aria2p list --pattern linux --filter status=paused
aria2p list --pattern '\.iso$' --sort=name --limit 10
```

Use `--pattern` for case-insensitive Python regular expressions and `--filter FIELD=VALUE` for exact field matches. Use `(?-i:...)` within a regex for case-sensitive matching. Repeated patterns use OR; every field filter must also match. Search options narrow the positional selection before sorting and limiting the results. See [Selecting downloads](docs/usage.md#selecting-downloads) for supported fields and examples.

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

To support me as an open-source software author,
consider donating or be a supporter through one of the following platforms

- [GitHub](https://github.com/sponsors/pawamoy)
- [Ko-fi](https://www.ko-fi.com/pawamoy)
- [Liberapay](https://liberapay.com/pawamoy/)
- [Patreon](https://www.patreon.com/pawamoy)
- [Paypal](https://www.paypal.me/pawamoy)

Thank you!

## Sponsors

<div id="sponsors" style="text-align: center;">
<div id="premium-sponsors">
<div id="bronze-sponsors"><b>Bronze sponsors</b><p>
<a href="https://www.nixtla.io/"><picture><source media="(prefers-color-scheme: light)" srcset="https://www.nixtla.io/img/logo/full-black.svg"><source media="(prefers-color-scheme: dark)" srcset="https://www.nixtla.io/img/logo/full-white.svg"><img alt="Nixtla" src="https://www.nixtla.io/img/logo/full-black.svg" style="height: 60px; "></picture></a><br>
</p><hr></div>
</div>
<p>
<a href="https://github.com/tiangolo"><img alt="tiangolo" src="https://avatars.githubusercontent.com/u/1326112?u=cb5d06e73a9e1998141b1641aa88e443c6717651&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/kolenaIO"><img alt="kolenaIO" src="https://avatars.githubusercontent.com/u/77010818?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/rstudio-sponsorship"><img alt="rstudio-sponsorship" src="https://avatars.githubusercontent.com/u/58949051?u=0c471515dd18111be30dfb7669ed5e778970959b&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/BenHammersley"><img alt="BenHammersley" src="https://avatars.githubusercontent.com/u/99436?u=4499a7b507541045222ee28ae122dbe3c8d08ab5&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/samuelcolvin"><img alt="samuelcolvin" src="https://avatars.githubusercontent.com/u/4039449?u=42eb3b833047c8c4b4f647a031eaef148c16d93f&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/machow"><img alt="machow" src="https://avatars.githubusercontent.com/u/2574498?u=c41e3d2f758a05102d8075e38d67b9c17d4189d7&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/analog-cbarber"><img alt="analog-cbarber" src="https://avatars.githubusercontent.com/u/7408243?u=fe0e7bf2882d1c9c901a341c2502e1518466527a&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/trevorWieland"><img alt="trevorWieland" src="https://avatars.githubusercontent.com/u/28811461?u=74cc0e3756c1d4e3d66b5c396e1d131ea8a10472&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/femtomc"><img alt="femtomc" src="https://avatars.githubusercontent.com/u/34410036?u=f13a71daf2a9f0d2da189beaa94250daa629e2d8&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/butterlyn"><img alt="butterlyn" src="https://avatars.githubusercontent.com/u/53323535?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/livingbio"><img alt="livingbio" src="https://avatars.githubusercontent.com/u/10329983?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/NemetschekAllplan"><img alt="NemetschekAllplan" src="https://avatars.githubusercontent.com/u/912034?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/15r10nk"><img alt="15r10nk" src="https://avatars.githubusercontent.com/u/44680962?u=f04826446ff165742efa81e314bd03bf1724d50e&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/rodolphebarbanneau"><img alt="rodolphebarbanneau" src="https://avatars.githubusercontent.com/u/46493454?u=6c405452a40c231cdf0b68e97544e07ee956a733&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/RapidataAI"><img alt="RapidataAI" src="https://avatars.githubusercontent.com/u/104209891?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/theSymbolSyndicate"><img alt="theSymbolSyndicate" src="https://avatars.githubusercontent.com/u/111542255?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/cmarqu"><img alt="cmarqu" src="https://avatars.githubusercontent.com/u/360986?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ChargeStorm"><img alt="ChargeStorm" src="https://avatars.githubusercontent.com/u/26000165?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/charmed-kubernetes"><img alt="charmed-kubernetes" src="https://github.com/charmed-kubernetes.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/canonical"><img alt="canonical" src="https://github.com/canonical.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/roboflow"><img alt="roboflow" src="https://avatars.githubusercontent.com/u/53104118?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/Cusp-AI"><img alt="Cusp-AI" src="https://avatars.githubusercontent.com/u/178170649?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ofek"><img alt="ofek" src="https://avatars.githubusercontent.com/u/9677399?u=386c330f212ce467ce7119d9615c75d0e9b9f1ce&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/activeloopai"><img alt="activeloopai" src="https://avatars.githubusercontent.com/u/34816118?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/MarcoGorelli"><img alt="MarcoGorelli" src="https://avatars.githubusercontent.com/u/33491632?u=7de3a749cac76a60baca9777baf71d043a4f884d&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ssbarnea"><img alt="ssbarnea" src="https://avatars.githubusercontent.com/u/102495?u=c7bd9ddf127785286fc939dd18cb02db0a453bce&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ramnes"><img alt="ramnes" src="https://avatars.githubusercontent.com/u/835072?u=3fca03c3ba0051e2eb652b1def2188a94d1e1dc2&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/getsentry"><img alt="getsentry" src="https://github.com/getsentry.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/tlambert03"><img alt="tlambert03" src="https://avatars.githubusercontent.com/u/1609449?u=922abf0524b47739b37095e553c99488814b05db&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/EricJayHartman"><img alt="EricJayHartman" src="https://avatars.githubusercontent.com/u/9259499?u=7e58cc7ec0cd3e85b27aec33656aa0f6612706dd&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/square"><img alt="square" src="https://github.com/square.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/blakeNaccarato"><img alt="blakeNaccarato" src="https://avatars.githubusercontent.com/u/20692450?u=bb919218be30cfa994514f4cf39bb2f7cf952df4&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/block"><img alt="block" src="https://github.com/block.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/doublegate"><img alt="doublegate" src="https://github.com/doublegate.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/tiendil"><img alt="tiendil" src="https://github.com/tiendil.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/bsoyka"><img alt="bsoyka" src="https://github.com/bsoyka.png" style="height: 32px; border-radius: 100%;"></a>
</p></div>

And 4 more private sponsors.

### Past sponsors

<div id="past-sponsors" style="text-align: center;">
<p>
<a href="https://github.com/pydantic"><img alt="pydantic" src="https://avatars.githubusercontent.com/u/110818415?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/Quansight-Labs"><img alt="Quansight-Labs" src="https://avatars.githubusercontent.com/u/42948208?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/squidfunk"><img alt="squidfunk" src="https://avatars.githubusercontent.com/u/932156?u=0253600adee0250b25f0cca6681da25e839197b3&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/logfire"><img alt="logfire" src="https://avatars.githubusercontent.com/u/54740855?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/siemens"><img alt="siemens" src="https://avatars.githubusercontent.com/u/624020?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/github"><img alt="github" src="https://avatars.githubusercontent.com/u/9919?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/schlich"><img alt="schlich" src="https://avatars.githubusercontent.com/u/21191435?u=6f1240adb68f21614d809ae52d66509f46b1e877&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/strawberry-graphql"><img alt="strawberry-graphql" src="https://avatars.githubusercontent.com/u/48071860?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/willmcgugan"><img alt="willmcgugan" src="https://avatars.githubusercontent.com/u/554369?u=1c943ad52c5b7eb8b04a217c69c1f43eeb7c915c&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/medecau"><img alt="medecau" src="https://avatars.githubusercontent.com/u/59870?u=f9341c95adaba780828162fd4c7442357ecfcefa&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/okio-ai"><img alt="okio-ai" src="https://avatars.githubusercontent.com/u/126168518?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/laenan8466"><img alt="laenan8466" src="https://avatars.githubusercontent.com/u/21331242?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/OdinManiac"><img alt="OdinManiac" src="https://avatars.githubusercontent.com/u/22727172?u=36ab20970f7f52ae8e7eb67b7fcf491fee01ac22&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/cmclaughlin"><img alt="cmclaughlin" src="https://avatars.githubusercontent.com/u/1061109?u=ddf6eec0edd2d11c980f8c3aa96e3d044d4e0468&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/blaisep"><img alt="blaisep" src="https://avatars.githubusercontent.com/u/254456?u=97d584b7c0a6faf583aa59975df4f993f671d121&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/cdwilson"><img alt="cdwilson" src="https://avatars.githubusercontent.com/u/14631?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/Alphadelta14"><img alt="Alphadelta14" src="https://avatars.githubusercontent.com/u/480845?u=31105ab93bb57b93246c9f34a7cb5b7206cc3753&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/leodevian"><img alt="leodevian" src="https://avatars.githubusercontent.com/u/167141781?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/lovelydinosaur"><img alt="lovelydinosaur" src="https://avatars.githubusercontent.com/u/647359?u=e576143c4bc15fc44c9bf42f04ff92f4fdc5955f&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/wrath-codes"><img alt="wrath-codes" src="https://avatars.githubusercontent.com/u/90050913?u=bef82e844613b6ccb314960aea632482e7726e80&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/wu-vincent"><img alt="wu-vincent" src="https://avatars.githubusercontent.com/u/8433134?u=6c5797ac4f8b471c720bdc5567ead61a29c4f4f6&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/NyckelAI"><img alt="NyckelAI" src="https://avatars.githubusercontent.com/u/78180924?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/matankley"><img alt="matankley" src="https://avatars.githubusercontent.com/u/69151308?u=1e60a6427a3d3a3deb34b2f558c8baa42b1a8d68&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/axgkl"><img alt="axgkl" src="https://avatars.githubusercontent.com/u/9989548?u=72369271dc6c959ac4b6fa433b12184a852a750f&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/SuperCowPowers"><img alt="SuperCowPowers" src="https://avatars.githubusercontent.com/u/6900187?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ipseitas"><img alt="ipseitas" src="https://avatars.githubusercontent.com/u/171422617?u=3d2af8f411cd195660140279be305d22b7980243&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/plotly"><img alt="plotly" src="https://avatars.githubusercontent.com/u/5997976?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/cs01"><img alt="cs01" src="https://avatars.githubusercontent.com/u/5715368?u=fa936e2b6e847041f343c83d2a7617c94ddc14c7&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/KC3ZVD"><img alt="KC3ZVD" src="https://avatars.githubusercontent.com/u/182820472?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/loopj"><img alt="loopj" src="https://avatars.githubusercontent.com/u/104009?u=da80977f49379090c2cc4fc906e8b2bae8442475&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/mmacy"><img alt="mmacy" src="https://avatars.githubusercontent.com/u/13394541?u=249831ba65120ef578c4c94749a08830d4eece5e&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/chrieke"><img alt="chrieke" src="https://avatars.githubusercontent.com/u/12833517?u=83e50879588e6ee792bd4783cd12b89bbcbe2c0b&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/squashed-migrations"><img alt="squashed-migrations" src="https://avatars.githubusercontent.com/u/78602249?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/patrick91"><img alt="patrick91" src="https://avatars.githubusercontent.com/u/667029?u=e35958a75ac1f99c81b4bc99e22db8cd665ae7f0&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/Investigamer"><img alt="Investigamer" src="https://avatars.githubusercontent.com/u/92750180?u=3fbd2ac0f30e2e27f36a02c82bc9b70594db5741&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/PGijsbers"><img alt="PGijsbers" src="https://avatars.githubusercontent.com/u/15890747?u=196ad33413bb6ac3f04a1e0c51a3afd57ff625d1&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ma7dev"><img alt="ma7dev" src="https://avatars.githubusercontent.com/u/17136125?u=2612961eeb65d8d06125af49b27ee191a2c03d26&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/EvieePy"><img alt="EvieePy" src="https://avatars.githubusercontent.com/u/29671945?u=d4e0dbe6baacabc42d08c8d53a85b0ac0f15fb65&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/RafaelWO"><img alt="RafaelWO" src="https://avatars.githubusercontent.com/u/38643099?u=56c676f024667ee416dc8b1cdf0c2611b9dc994f&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/gamer-6969"><img alt="gamer-6969" src="https://avatars.githubusercontent.com/u/78274246?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/jonghwanhyeon"><img alt="jonghwanhyeon" src="https://avatars.githubusercontent.com/u/1588996?u=dc49a5d887be7132111b6ca3d847eff0c4c05e8a&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/karolzlot"><img alt="karolzlot" src="https://avatars.githubusercontent.com/u/11590960?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/KyleKing"><img alt="KyleKing" src="https://avatars.githubusercontent.com/u/3784339?u=59f8cc4f32bd1a7975775b985e3bee10bfc009d4&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/mqje"><img alt="mqje" src="https://avatars.githubusercontent.com/u/26004843?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/tarsil"><img alt="tarsil" src="https://avatars.githubusercontent.com/u/11027931?u=854cfdb91508a0663fea4dfddefa31a451cac2aa&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/Mai0313"><img alt="Mai0313" src="https://avatars.githubusercontent.com/u/21039366?u=289566de49000eb197676adebe4a8d49a3d2b29b&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/EdDanileyko"><img alt="EdDanileyko" src="https://avatars.githubusercontent.com/u/22099635?u=4adcc37fa34581a147ea00036201850ebf2a7ad6&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/yourkin"><img alt="yourkin" src="https://avatars.githubusercontent.com/u/178984?u=b43a7e5f8818f7d9083d3b110118d9c27d48a794&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/bskinn"><img alt="bskinn" src="https://github.com/bskinn.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/mega-jpg"><img alt="mega-jpg" src="https://github.com/mega-jpg.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/niccokunzmann"><img alt="niccokunzmann" src="https://github.com/niccokunzmann.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/vinogradovkonst"><img alt="vinogradovkonst" src="https://github.com/vinogradovkonst.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ragingenby"><img alt="ragingenby" src="https://github.com/ragingenby.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ozeranskii"><img alt="ozeranskii" src="https://github.com/ozeranskii.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/xerrion"><img alt="xerrion" src="https://github.com/xerrion.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/dabrowski-adam"><img alt="dabrowski-adam" src="https://github.com/dabrowski-adam.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/matias-ceau"><img alt="matias-ceau" src="https://github.com/matias-ceau.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/brittek"><img alt="brittek" src="https://github.com/brittek.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/carterperez-dev"><img alt="carterperez-dev" src="https://github.com/carterperez-dev.png" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/Kaveesha-Induwara"><img alt="Kaveesha-Induwara" src="https://avatars.githubusercontent.com/u/72741520?u=a96adc5e2a5b9b4b8800bb707f10ae5f2a9b7c4a&amp;v=4" style="height: 32px; border-radius: 100%;"></a>
</p></div>

And 22 more private sponsors.

*All my sponsors are displayed here. Their interest in this specific project may vary.*
