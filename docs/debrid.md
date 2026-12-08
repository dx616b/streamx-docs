# Debrid settings

StreamX supports **TorBox** and **Real-Debrid** HTTP streams alongside regular BitTorrent streams, depending on server configuration and provider availability.

## Configure your account

1. Open your StreamX server's `/configure` page over a trusted connection.
2. Enter your TorBox API token and/or Real-Debrid token in the appropriate field.
3. If offered, choose **Only** to hide P2P streams for the selected provider.
4. Save, then install or refresh the generated manifest in Stremio.

TorBox's cached-only option restricts results to instantly cached files when available. Available options can vary with the installed StreamX version.

!!! warning "Tokens and install links are private"
    Provider tokens and personalized manifest URLs are credentials. Encoding configuration into an install link does not encrypt it. Do not share them or include them in public reports. Only provide tokens to a server operator you trust.

## If no debrid streams appear

- Check that your provider account and token are valid.
- Confirm the updated manifest is installed in Stremio.
- Check whether a cached-only option is excluding the requested title.
- Ask the server operator to check provider connectivity and server-side configuration.

Follow your provider's account and IP-use policies. For further help, see [Troubleshooting](troubleshooting.md).
