## QKW config file

The config file path can be retrieved using 
```bash
qkw -cfgfile
```
and by default the databases and the config file is in `/etc/qkw-data/`, with the environment variable `QKW_CONFIG` pointing to it. 

```
version_info: 1.0
docs: www.github.com/ravijanjam/wiki
cmd:
  search:
    db: /etc/qkw-data/mydata-1.db
    table: C0,C1,C2,C3
  insert:
    db: /etc/qkw-data/mydata-1.db
    table: C0
dir:
  search:
    db: /etc/qkw-data/mydata-2.db
    table: D0,D1,D2,D3
  insert:
    db: /etc/qkw-data/mydata-2.db
    table: D0

```

As you can see, `C0,D0` are the insert tables for the types _C_ and _D_ respectively. A maximum of four databases could be added and with unlimited number of tables. For illustration, only 2 databases are considered here. 

The insert table is the one actively edited whenever information is added. The rest of them are used for search, and retrieval. Also, note since `D0,C0` are in both insert, and search so that the most recently added information becomes searchable. 

If you prefer to have more organization, then depending on the workflow you have adopted, you can switch config files easily using qkw.  
