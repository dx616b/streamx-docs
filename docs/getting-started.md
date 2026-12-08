# Install StreamX in Stremio

These instructions are for users of an existing StreamX server. This public repository does not include the application source or a self-hosting deployment package.

## What you need

- Stremio installed on your device.
- A reachable StreamX server address from the person operating your instance.
- Any personal provider credentials required by your chosen configuration.

Only use a server operator you trust. Personalized configuration may contain credentials that the server processes.

## Configure and install

1. Open your server's `/configure` page, for example `https://streamx.example.com/configure`. This is a placeholder, not a public StreamX service.
2. Choose the options available on your instance. If you use debrid, see [Debrid settings](debrid.md).
3. Use the install link provided by the configure page, or copy its generated manifest URL into Stremio's addon installation field.
4. Confirm installation in Stremio.
5. Search for a title and look for the StreamX catalogs or streams.

Stremio's menu names and custom-addon installation options differ across desktop, mobile, web, and TV clients. If your device cannot install a custom addon directly, use a supported client signed into the same Stremio account and let the addon list sync.

!!! warning "Keep personalized URLs private"
    A generated manifest URL can contain encoded personal configuration. Encoding is not encryption. Do not post the URL in issues, screenshots, or chat.

## Reachability

- `localhost` refers to the device running Stremio, not a different server.
- A LAN-only server must be reachable from the playback device on that network.
- Remote and browser-based clients may require HTTPS with a trusted certificate. Ask your server operator for the correct address.

## Find something to watch

Try `mystery movies 1930s` or `crime series 7.5+`. Movies and series use separate catalogs, so check the appropriate StreamX result row.

See the [Search guide](search-guide.md) for supported syntax. If StreamX returns no results, start with [Troubleshooting](troubleshooting.md).
