# Ports, HTTPS and node certificate

A document for the integration engineer: which ports a FACEPLATE node opens, how to change a port or keep HTTPS only, how to replace the node certificate and keep track of its validity, and what to repeat after an update.

# Contents

- [Glossary](#glossary)
- [Introduction](#introduction)
- [Main part](#main-part)
    - [Node ports](#node-ports)
    - [HTTP and HTTPS](#http-and-https)
    - [Port settings](#port-settings)
    - [Node certificate](#node-certificate)
    - [After an update](#after-an-update)
- [Conclusion](#conclusion)

# Glossary

| Term | Meaning |
|---|---|
| Port | The number in the address by which a browser or an external system connects to the node, for example 9000 in `http://<server>:9000` |
| HTTP | A connection without encryption: the user name, password and data travel over the network as plain text |
| HTTPS | An encrypted connection. The node needs a certificate for it |
| Node certificate | Three files in the folder `faceplate/etc/certs`: `node.cert.pem` is the certificate, `node.key.pem` is its key, `ca-chain.cert.pem` holds the certificates it is signed with. The browser uses the certificate to check that it has connected to this very server |
| Self-signed certificate | A certificate you issue yourself with a command on the server. The browser trusts it only if it is added to the trusted certificates on the workstation |
| Settings file | A text file in the folder `faceplate/releases/<version>/apps`. The node reads it at start |

# Introduction

A FACEPLATE node accepts connections on several ports: Studio and Runtime, the ECOMET management page, IoT HTTP and WebSocket servers. Each of them has two ports, one for HTTP and one for HTTPS. All HTTPS ports of the node can work with one certificate, the node certificate.

You need this document when you:

- open ports in the firewall between workstations and the server;
- keep encrypted connections only, so that passwords do not travel over the network as plain text;
- replace the certificate shipped with FACEPLATE with your own, or renew a certificate that is about to expire.

You need access to the server files and console and the right to stop the node, see [Starting and stopping a node](../start_stop/start_stop.md). To replace the certificate, you need a certificate and key for the server name.

# Main part

## Node ports

| Port | Connection | What opens | As shipped | Settings file |
|---|---|---|---|---|
| 9000 | HTTP | [Studio](../../general/interfaces/interfaces.md#studio) and [Runtime](../../general/interfaces/interfaces.md#runtime) | On | [`fp.faceplate.config`](#studio-and-runtime) |
| 9443 | HTTPS | [Studio](../../general/interfaces/interfaces.md#studio) and [Runtime](../../general/interfaces/interfaces.md#runtime) | On | [`fp.faceplate.config`](#studio-and-runtime) |
| 8000 | HTTP | [ECOMET management page](../ecomet/ecomet.md) | On | [`fp.ecomet.config`](#ecomet-management-page) |
| 8443 | HTTPS | [ECOMET management page](../ecomet/ecomet.md) | Off | [`fp.ecomet.config`](#ecomet-management-page) |
| 7080 | HTTP | [IoT HTTP servers](../../data_collection/IoT/http.md#iot_http_server_connection) | On | [`fp_iot_http.config`](#iot-http-and-websocket-servers) |
| 7443 | HTTPS | [IoT HTTP servers](../../data_collection/IoT/http.md#iot_http_server_connection) | On | [`fp_iot_http.config`](#iot-http-and-websocket-servers) |
| 6080 | WebSocket (`ws://`) | [IoT WebSocket servers](../../data_collection/IoT/websocket.md#iot_websocket_server_connection) | On | [`fp_iot_websocket.config`](#iot-http-and-websocket-servers) |
| 6443 | Encrypted WebSocket (`wss://`) | [IoT WebSocket servers](../../data_collection/IoT/websocket.md#iot_websocket_server_connection) | On | [`fp_iot_websocket.config`](#iot-http-and-websocket-servers) |

"On" means that right after installation the node accepts connections on this port, even if the project has no objects that use it: for example, the IoT ports work without any IoT HTTP or WebSocket servers in the project. Whether the port can be reached from workstations is decided by the firewall.

Open in the firewall only the ports that are used. For example, if the project has no IoT HTTP or WebSocket servers, workstations do not need ports 7080, 7443, 6080 and 6443.

Between the servers of a cluster, port 4369 and the inter-node port are needed as well, see [«Storage», section «Preparing the servers»](../../data_storage/storage/storage.md#preparing-the-servers).

## HTTP and HTTPS

HTTP and HTTPS are two separate settings, each with its own port, and they work at the same time: Studio and Runtime open both at `http://<server>:9000` and at `https://<server>:9443`. Enabling HTTPS does not turn off HTTP.

While HTTP is open, a user can sign in over it too, and then the user name and password travel over the network as plain text. To keep encrypted connections only, turn off the HTTP port, see [Port settings](#port-settings). Studio and Runtime work fully over HTTPS and do not need the HTTP port for that.

## Port settings

Ports are set in the settings files in the folder `faceplate/releases/<version>/apps`. The procedure is the same for each of them:

1. Stop the node, see [Starting and stopping a node, section "Stopping"](../start_stop/start_stop.md#stopping).
2. Change the lines in the settings file as shown below. Change only the port number or the indicated part of the line; keep the commas and brackets.
3. Start the node. The changes take effect from this start.

The setting is made on every node of the cluster.

### Studio and Runtime

In the file `fp.faceplate.config`:

```
{http,9000},
{https,9443},
```

- Another port: replace the number, for example `{http,9080},`. The address changes with it: `http://<server>:9080/fp/studio`.
- Turn a port off: replace the number with `undefined`. For example, `{http,undefined},` leaves Studio and Runtime on HTTPS only, port 9443.

### ECOMET management page

In the file `fp.ecomet.config`, HTTP is on and HTTPS is off:

```
{http,[
    {port,8000}
]},
{https,undefined},
```

- Turn on HTTPS on port 8443: replace the line `{https,undefined},` with:

    ```
    {https,[{port,8443},{cacertfile,"etc/certs/ca-chain.cert.pem"},{certfile,"etc/certs/node.cert.pem"},{keyfile,"etc/certs/node.key.pem"}]},
    ```

    The page opens at `https://<server>:8443/static/admin.html` with the node certificate.

- Turn off HTTP: replace the three lines `{http,[` … `]},` with `{http,undefined},`. The address with port 8000 stops opening.
- Another port: replace the number after `port`.

### IoT HTTP and WebSocket servers

The file `fp_iot_http.config` has two blocks, one per port:

```
{listeners, [
  #{
    type => http,
    port => 7080
  },
  #{
    type => https,
    port => 7443,
    ssl => default
  }
]}
```

The file `fp_iot_websocket.config` is built the same way: a block `type => ws` with port 6080 and a block `type => wss` with port 6443.

- Another port: replace the number after `port =>`.
- Turn a port off: delete its block from `#{` to `}` together with the comma between the blocks. For example, for IoT servers to accept HTTPS only:

    ```
    {listeners, [
      #{
        type => https,
        port => 7443,
        ssl => default
      }
    ]}
    ```

- Node certificate: `ssl => default` means the IoT module's certificate. For ports 7443 and 6443 to work with the node certificate, replace `ssl => default` in both files with:

    ```
    ssl => #{cacertfile => "etc/certs/ca-chain.cert.pem", certfile => "etc/certs/node.cert.pem", keyfile => "etc/certs/node.key.pem"}
    ```

    Specify all three files.

## Node certificate

The certificate shipped with FACEPLATE is the same in every installation and is not issued for your server, so the browser does not trust it and warns on every HTTPS connection. For work on site, replace it with a certificate for your server.

| Port | Where it takes the certificate from |
|---|---|
| 9443 | The files in `faceplate/etc/certs` |
| 8443 | The files in `faceplate/etc/certs`, from the line that turns HTTPS on in `fp.ecomet.config` |
| 7443, 6443 | The certificate built into the IoT module; the files in `faceplate/etc/certs` after the `ssl` setting, see [IoT HTTP and WebSocket servers](#iot-http-and-websocket-servers) |

### Replacing the certificate

A self-signed certificate can be issued by yourself with the command below: `<days>` is the validity in days, `<name>` and `<IP address>` are what users type in the address bar:

```
openssl req -x509 -newkey rsa:2048 -nodes -days <days> -subj "/CN=<name>" -addext "subjectAltName=DNS:<name>,IP:<IP address>" -keyout node.key.pem -out node.cert.pem
```

For the browser not to warn about the certificate, the certificate, or the certificate it is signed with, is added to the trusted certificates on the workstations.

Requirements for any certificate:

- issued for the name or IP address that users type in the address bar;
- the key without a password;
- all files in PEM format: text files that begin with the line `-----BEGIN`.

Replacement procedure:

1. Stop the node.
2. Save a copy of the folder `faceplate/etc/certs`.
3. Put into `faceplate/etc/certs` under the same names:
    - the certificate into `node.cert.pem`;
    - the key into `node.key.pem`;
    - into `ca-chain.cert.pem`: if the certificate is signed with other certificates, those certificates in one file, the one that signed your certificate first; for a self-signed one, a copy of the certificate itself.
4. If you use the IoT HTTPS ports, check that `ssl` with the node certificate is set in `fp_iot_http.config` and `fp_iot_websocket.config`, see [IoT HTTP and WebSocket servers](#iot-http-and-websocket-servers).
5. Start the node.
6. Check every HTTPS port: open the address in the browser, click the icon to the left of the address and open the certificate details; they must show your server name and the new validity. The same on the server with the command:

    ```
    openssl s_client -connect <server>:<port> </dev/null 2>/dev/null | openssl x509 -noout -subject -enddate
    ```

The certificate files are in the installation directory of each node, so on every node of the cluster they are replaced separately, with a certificate for that node's name.

### Validity

A certificate has a validity period. After it ends, the browser no longer trusts the connection and shows a warning on all HTTPS ports that work with this certificate. Keep track of the date and replace the certificate in advance. The end date is shown in the certificate details in the browser, by the command from step 6, or by a command in the folder that contains the installation directory:

```
openssl x509 -enddate -noout -in faceplate/etc/certs/node.cert.pem
```

If the HTTP port is not turned off, the interface opens over HTTP with an expired certificate as well, but without encryption.

## After an update

Unpacking the distribution during a [minor](../update/minor.md) or [major](../update/major.md) update puts the shipped certificate into `faceplate/etc/certs`, and the new version's settings files with default ports into `faceplate/releases/<version>/apps`.

Your files are kept in the backup of the installation directory made before the update. After unpacking and before starting the node, restore the files `faceplate/etc/certs` from it and repeat the changes in the new version's settings files: the previous files are in the backup under `releases/<previous version>/apps`.

# Conclusion

1. The node opens Studio and Runtime on 9000 and 9443, the ECOMET page on 8000, IoT servers on 7080, 7443, 6080 and 6443; HTTPS of the ECOMET page (8443) is turned on separately.
2. HTTP and HTTPS work at the same time; to keep encrypted connections only, the HTTP port is turned off.
3. Ports are changed and turned off in the settings files `faceplate/releases/<version>/apps` with the node stopped, on every node of the cluster.
4. The shipped certificate is replaced with your own in `faceplate/etc/certs`; the IoT HTTPS ports are switched to it with the `ssl` setting.
5. The certificate validity is checked in advance.
6. After an update, your certificate is restored and the changes in the settings files are repeated.
