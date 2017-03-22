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

## config upstreams

upstream connection can be configured from the /sys/upstream node, or it can be modified in file system directly before the cbroker starts

each upstream configuration is a different file in the upstream folder
```json
{"name": "rnd", "brokerName": "mybroker", "url": "http://rnd.iot-dsa.org", "token": "qwertyuiopasdfghjklzxcvbnm", "enabled": true, "group": ":config"}
```

* name : name of the upstream broker name, must be same as the file name in the upstream folder
* brokerName : name of the current broker that will be shown under the upstream broker
* url : the connection url of the upstream broker
* token : the token to be used when connects to upstream broker
* group : the permission group that the current broker give the upstream broker


## config tokens

token can be configured in /sys/tokens/root,  or it can be modified in file system directly before the cbroker starts

each token is a different file in the token folder

```json
{"$$timeRange": null, "$$token": "47S7ybkxV6ka7Ha6zIHsFl16wiYwu4i8EGYlqdzK7NQw5Rus", "$$mamaged": false, "$$group": ":write"}
```

* $$timeRange : the time range that the token is allowed, null means unlimited
* $$token : the full token data, must be 48 characters long
   * the file name of the token must be the first 16 characters of the full token string
* $$managed : whether to delete all the associated dslinks when the token is deleted
* $$group : the permission group that will be assigned to the dslink that connects with this token
