# blazevpn
API for blaze vpn android vpn service 
# Example
```nim
import asyncdispatch, blazevpn, json

let data = waitFor get_servers()
for server in data:
  echo server["ip"].getStr() & ":" & $server["port"]
  echo server["country_code"].getStr() & ": " & server["city"].getStr()
  echo server["protocol"].getStr()
  echo server["vpn_username"].getStr() & ": " & server["vpn_password"].getStr()
```

# Launch (your script)
```
nim c -d:ssl -r  your_app.nim
```
