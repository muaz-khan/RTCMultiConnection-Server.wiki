`config.json` is a JSON file.

```json
{
  "socketURL": "/",
  "dirPath": "../RTCMultiConnection/",
  "homePage": "/demos/index.html",
  "socketMessageEvent": "RTCMultiConnection-Message",
  "socketCustomEvent": "RTCMultiConnection-Custom-Message",
  "port": "9001",
  "enableLogs": "true",
  "autoRebootServerOnFailure": "true",
  "isUseHTTPs": "false",
  "sslKey": "./fake-keys/privatekey.pem",
  "sslCert": "./fake-keys/certificate.pem",
  "sslCabundle": "",
  "adminUserName": "username",
  "adminPassword": "password"
}
```

**PFX** on windows? i.e. **SSL on windows**:

```json
{
  "isUseHTTPs": "true",
  "sslKey": "/ssl/server.pfx"
}
```

`dirPath` is recommended to be an absolute path. However relative paths are also accepted. `dirPath` stands for HTML directory path.

```json
{
  "dirPath": "/var/www/html/"
}
```

Keep `dirPath` empty to force same directory:

```json
{
  "dirPath": ""
}
```