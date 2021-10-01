# ustat
minimalistic script in BASH sends metrics to supported databases:  
* influxdb  
* opentsdb *  
* prometheus *  
* graphite *  
* elasticsearch *  

# 1️⃣ INSTALL ustat

⭐️ download latest version from [Github ustat page](https://github.com/visaroy/ustat)  
⭐️ on Linux machine with bash shell, extract `ustat-master.zip` and run `./install.sh` as below

 ``` shell
 wget https://github.com/visaroy/ustat/archive/refs/heads/master.zip
 unzip -o ./master.zip
 cd ./ustat-master
 sh ./install.sh
 ```

 or (when reinstall)
``` shell
sh ./install.sh --force
```

[See less on `ustat` page...](https://github.com/visaroy/ustat/wiki)  

# 2️⃣ EDIT config file
⭐️ edit `/etc/ustat.conf`  
# global options
```
[agent]
  interval="5s"
```
send metrics to:

# [influxdb](https://github.com/influxdata/influxdb)
#####  [[outputs.influxdb]]
☝️ please note:  
in this case your [`influxdb`](https://github.com/influxdata/influxdb) database is available at `http://localhost:8086`
```
[[outputs.influxdb]]
  urls = ["http://localhost:8086"]
  database = "database_name"
```

# [opentsdb](https://github.com/OpenTSDB/opentsdb)
#####  [[outputs.opentsdb]]
☝️ please note:  
in this case your [`opentsdb`](https://github.com/OpenTSDB/opentsdb) database is available at `http://localhost:4242`
```
[[outputs.opentsdb]]
  urls = ["http://localhost:4242"]
  database = "opentsdb_database_name"
```

# [prometheus](https://github.com/prometheus/prometheus)
#####  [[outputs.prometheus]]  
☝️ please note:  
in this case your [`prometheus`](https://github.com/prometheus/prometheus) database is available at `http://localhost:9090`
```
[[outputs.prometheus]]
  urls = ["http://localhost:9090"]
  database = "prometheus_database_name"
```

# [graphite](https://github.com/graphite-project)
#####  [[outputs.graphite]]  
☝️ please note:  
in this case your [`opentsdb`](https://github.com/graphite-project) database is available at `http://localhost:8080`
```
[[outputs.graphite]]
  urls = ["http://localhost:8080"]
  database = "graphite_database_name"
```

# 3️⃣ USAGE

☝️ `ustat` is ready as a service:  
and in default sends metrics to the database from `/etc/ustat.conf`
``` shell
service ustat start
```
or
``` shell
/etc/init.d/ustat start
```

# 🔣 MORE COMMANDS

## -h
``` shell
ustat -h
```
``` shell
usage: ustat [-option]
  -b                     verbose
  -c                     create database
  -d                     drop database
  -i [database]          database name
  -o [network_interface] network interface eg. -o eth0
  -p                     read proc load
  -r                     read database
  -s                     show databases
  -t [interval]          interval in seconds eg. -t 5
  -w                     write a point to influxdb database
```

☝️ `ustat` is ready as a command line bash script:

## -s show all databases
``` shell
ustat -s
```
☝️ TIP: use -s option  
⭐️ EXAMPLE: ustat -s

## -r read default database
``` shell
ustat -r
```
☝️ TIP: use -r option  
⭐️ EXAMPLE:  
`ustat -r` check if default database exists  
`ustat -i database -r` check if particular database exists

## -c create default database
``` shell
ustat -c
```
☝️ TIP: use -c option  
⭐️ EXAMPLE:  
`ustat -c` create default database  
`ustat -i db1 -c` create 'db1' database on the server


## -d drop default database
``` shell
ustat -d
```
☝️ TIP: use -d to drop default database  
⭐️ EXAMPLE:  
`ustat -d`  drop default database  
`ustat -i database1 -d` drop 'db1' database on the server

## -i [database_name]
``` shell
ustat -i [database_name]
```
☝️ TIP: use -i operate on other database   
⭐️ EXAMPLE:  
`ustat -i db1` set 'db1' database

## -w
``` shell
ustat -w # write metrics to the database
```
☝️ TIP: this is default command option used in the service '/etc/init.d/ustat'  
⭐️ EXAMPLE:  
`ustat -w` write metrics to default database  
`ustat -i db1 -w` write metrics to 'db1' database
