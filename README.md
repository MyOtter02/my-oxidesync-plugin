**Guides: English only.**

# CineSrc

Declarative [Oxidesync](https://github.com/WonderWeasel01/oxidesync) plugin. It maps TMDB ids to [cinesrc.st](https://cinesrc.st) embed URLs. Official builds do not load custom player modules.

## Install

Settings → Extensions → Install from author URL:

```text
https://raw.githubusercontent.com/MyOtter02/my-oxidesync-plugin/main/plugin.json
```

The repository must be **public**, and this file must be on the `main` branch. Confirm the third-party warning, then enable the plugin.

## What it unlocks

| Capability | Effect |
|------------|--------|
| `play` | Play / Continue Watching opens the CineSrc iframe |
| `tv-proxy` | Play on TV uses the same embed URL through the core proxy |
| `party-share` | Catalog in the watch room resolves through the same templates |

Movie template:

```text
https://cinesrc.st/embed/movie/{id}
```

Series template (`s` / `e` are the season and episode):

```text
https://cinesrc.st/embed/tv/{id}?s={season}&e={episode}
```

## Test

1. Open the raw `plugin.json` URL in a browser. It must show JSON, not a GitHub page and not a 404.
2. Install and enable it in Oxidesync.
3. Open a movie (for example TMDB `550`) and press **Play**.
4. Open a series episode and press **Play**. The iframe URL should contain `s` and `e`.
5. In a watch room, add a title from the catalog.
6. **Play on TV** only after the core LG TV proxy is paired. A black screen there is the TV embed or proxy, not a missing `tv-proxy` flag.

## Not in this pack

Oxidesync rejects remote JavaScript. These pieces from the old in-repo module are not installed:

- custom `postMessage` player
- server picker (`nebula`, `lisbon`, and the rest)
- soft next-episode (`series-next`), which needs `parseSeriesPlaying` in a module

The generic player iframes the URL with the embed’s own controls.

## License

Plugin manifest and branding in this repo: MIT.  
The stream host at cinesrc.st stays under that provider’s terms.
