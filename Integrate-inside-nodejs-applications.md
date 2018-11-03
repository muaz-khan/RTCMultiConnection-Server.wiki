This wiki explains how to `require` and use inside your own nodejs codes.

```javascript
require('rtcmulticonnection-server')();
```

Or

```javascript
require('rtcmulticonnection-server')({
    config: 'config.json',
    logs: 'logs.json'
});
```

Or

```javascript
function resolveURL(url) {
    var isWin = !!process.platform.match(/^win/);
    if (!isWin) return url;
    return url.replace(/\//g, '\\');
}

require('rtcmulticonnection-server')({
    config: __dirname + resolveURL('/config.json'),
    logs: __dirname + resolveURL('/logs.json')
});
```