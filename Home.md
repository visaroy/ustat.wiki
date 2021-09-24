# ustat
minimalistic script in BASH sends metrics to supported databases:  
• influxdb  
• *opentsdb*  
• *prometheus*  
• *graphite*  
• *elasticsearch*  

## -h
``` shell
usage: ustat [-option]
  -b                     verbose
  -c                     read_database
  -d                     drop_database
  -i [database]          database name
  -o [network_interface] network interface eg. -o eth0
  -p                     read_proc_load
  -r                     read_database
  -s                     show_databases
  -t [interval]          interval in seconds eg. -t 5
  -w                     write a point to influxdb database
```

