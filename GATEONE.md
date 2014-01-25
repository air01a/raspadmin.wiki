## Description

## Requirement


## Configuration

```
vim /etc/gateone/conf.d/20authentication.conf
"auth": "none" => "auth": "api" 

/etc/gateone/conf.d/10server.conf
"certificate":
"keyfile"

gateone --new_api_key
cat /etc/gateone/conf.d/30api_keys.conf
"api_keys": {
                "YZmT2YTVhZDDsdqQsydsqdjkslqldjkqskldjqslkdjqsQSDZ": "OSsqlsSQkEZ1ENsdsqTg4MSQDSQWNissqaaaez"
            }
```

/etc/raspadmin/gateone.conf
```
[GATEONE]
port=443
user=pi
apikey=
secret=
autoconnectUrl=
```

## Usage
