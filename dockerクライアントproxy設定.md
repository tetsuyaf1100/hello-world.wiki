docker client 17.0.3移行で、proxyを設定する場合  

* ~/.docker/docker.config
```
 "proxies":
 {
   "default":
   {
     "httpProxy": "http://127.0.0.1:3001",
     "httpsProxy": "http://127.0.0.1:3001",
     "noProxy": "localhost,*.example.com"
   }
 }
```
