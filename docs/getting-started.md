# Install StreamX in Stremio

**[Configure and install StreamX](https://streamx.electron.al/configure)** · **[StreamX on Stremio Addons](https://stremio-addons.net/addons/streamx)**

Use the configure page to create your personalized Stremio install. If you use another StreamX instance, follow the same steps on that server's configure page.

## What you need

- Stremio installed on your device.
- Access to the [StreamX configure page](https://streamx.electron.al/configure), or another instance you trust.
- Any personal provider credentials required by your chosen configuration.

Only use a server operator you trust. Personalized configuration may contain credentials that the server processes.

## Configure and install

1. Open the [StreamX configure page](https://streamx.electron.al/configure). You can also find the addon through its [Stremio Addons listing](https://stremio-addons.net/addons/streamx).
2. Enter an **install name and salt**. Reuse the same pair when returning to keep a stable personalized URL. Keep the salt private; it does not appear in the install URL.
3. If you enable **For you**, review the watched and searched lists used for personalized picks.
4. Choose your movie/series catalogs and search options. Basic search does not need an LLM; optional AI search requires a provider/key.
5. Optionally add TorBox or Real-Debrid for HTTP streams. Magnet/torrent links can work without a debrid token. See [Debrid settings](debrid.md).
6. Continue to **Install** and use the generated Stremio install link, or copy its manifest URL into Stremio's addon installation field. A bare server URL is not a substitute for the personalized link.
7. Confirm installation in Stremio, then search for a title and look for the StreamX catalogs or streams.

Stremio's menu names and custom-addon installation options differ across desktop, mobile, web, and TV clients. If your device cannot install a custom addon directly, use a supported client signed into the same Stremio account and let the addon list sync.

!!! warning "Keep personalized URLs private"
    Treat your generated manifest URL as a private access link. Do not post it, your salt, or provider credentials in issues, screenshots, or chat.

## Reachability

- `localhost` refers to the device running Stremio, not a different server.
- A LAN-only server must be reachable from the playback device on that network.
- Remote and browser-based clients may require HTTPS with a trusted certificate. Ask your server operator for the correct address.

## Find something to watch

Try `mystery movies 1930s` or `crime series 7.5+`. Movies and series use separate catalogs, so check the appropriate StreamX result row.

See the [Search guide](search-guide.md) for supported syntax. If StreamX returns no results, start with [Troubleshooting](troubleshooting.md).
