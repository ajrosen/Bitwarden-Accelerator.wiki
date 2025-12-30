# Network settings

It is unlikely that you will need to change Bitwarden Accelerator's default network settings. One scenario that might require changes however is having a proxy server.

Bitwarden Accelerator relies on two network connections.

1. Bitwarden CLI's access to the Bitwarden vault
2. Bitwarden Accelerator's access to the [Bitwarden CLI server](https://bitwarden.com/help/cli/#serve) process

If a Bitwarden client, such as the CLI or desktop application, cannot reach the server hosting your vault, ask your network administrator for assistance.

There are a few things to note about the workflow's connection to the Bitwarden CLI server process when troubleshooting.

Bitwarden Accelerator runs ***bw serve*** to communicate with the vault server. It then uses [cURL](https://github.com/curl/curl) to communicate with the ***bw serve*** process.

> Biwarden Accelerator -> `curl` -> `bw serve` -> Bitwarden vault

***bw serve*** accepts two options: *\--hostname* and *\--port*. The default values are *localhost* and *8087*, respectively. Those are also the default values that Bitwarden Accelerator uses. ***bw serve*** listens for connections using **only** IPv4 ***or*** IPv6, but never both. If ***bw serve*** is started with a *hostname* it will use IPv6. If it is started with an *IP address* it will use the protocol defined by the address. I.e., `bw serve --hostname localhost` will use IPv6, `bw serve --hostname 127.0.0.1` will use IPv4, and `bw serve --hostname ::1` will use IPv6.

Bitwarden Accelerator uses the same hostname and port values when calling `curl` as it does for the `bw serve` command. When using a hostname instead of an IP address, cURL will try both and IPv4 and IPv6 addresses that the hostname resolves to. Thus the default configuration works smoothly.

This might be a problem if you have a local proxy server between `curl` and `bw serve`.

> Bitwarden Accelerator -> `curl` -> *proxy* -> `bw serve` -> Bitwarden vault

In this configuration the port number will be different for the *curl -> proxy* connection than it is for the *proxy -> bw serve* connection. You can adapt the workflow for this by setting [environment variables](https://www.alfredapp.com/help/workflows/advanced/variables/#environment) in the workflow's configuration.

For the *proxy -> bw serve* connection, you can override the workflow's default *hostname* and *port* by setting the ***bwhost*** and ***bwport*** environment variables.

You can change the way cURL connects to the proxy server by setting a ***CURL_OPTS*** environment variable. The value will be passed as additional command-line options to cURL, as described in the [man page](https://curl.se/docs/manpage.html).

<img width="760" alt="Environment Variables" src="https://github.com/user-attachments/assets/0941a95b-8a08-4394-a178-fb776dc17727"/>

cURL has *a lot* of options for proxies. You will probably need only the `--proxy`, `--noproxy`, or `--preproxy` options.

### Why not the workflow's configuration window?

The configuration window is already a little busier than I would like, and I expect this to be a rare necessity. I will add networking options if there is enough demand.