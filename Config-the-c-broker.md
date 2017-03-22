## broker.json

```json
{
  "http": {
    "enabled": true,
    "host": "0.0.0.0",
    "port": 8100
  },
  "https": {
    "enabled": true,
    "host": "0.0.0.0",
    "port": 8463,
    "certName": "server.pem",
    "certKeyName": "key.pem"
  },
  "log_level": "info",
  "allowAllLinks": true,
  "maxQueue": 1024,
  "defaultPermission": null,
  "storage": {
    "path": "."
  }
}
```

* https
  * certName : the file name of the certificate file under the certs folder
  * certKeyName : the file name of the certificate private key under the certs folder
* log_level : the log level, can be  fatal, error, warn, info, debug
* allowAllLinks : whether unknow dslinks will be accepted by default
* maxQueue : max queue size in the qos 1 or qos 3 subscription
* defaultPermission : the default permission list [details](https://github.com/IOT-DSA/docs/wiki/Permission-List-for-the-Root)
* storage, the default storage path

