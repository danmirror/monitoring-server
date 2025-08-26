### step by step

##### run
```
$ docker compose up -d 
```

##### remove
```
$ docker compose down
```

##### Connection
- go to grafana <ip>:3000
- connection -> Data Source
- add new Data source -> prometheus
- put your prometheus network on connection 
```
    exp : http://192.168.29.122:9090
```
- click save & test

##### Dashboard
- go to Dashboard
- new -> import
- put ID 1860 
- click load
