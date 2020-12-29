The _dir_ tables are useful for directory level operations. 

Create a _dir_ table 
```bash
qkw -D -cT dtable_name
```

Add this table to your _dir insert table_ in the configuration file
```bash
qkw -cfgfile
```

Add a few directories via _K:V_ format
```bash
qkw -iD abc:"a/b/c/d"
qkw -iD dfh.z:"/d/f/h/x/y/z/"
qkw -iD dfh.u:"/d/f/h/x/y/z/v/w/u/"
```
Or visit a few directories and let _qkw_ deduce the path
```bash
qkw -addpath <label>
```

Get the list of all the added tags
```bash
qkw -lDA 
```
```
abc:a/b/c/d
dfh.z:/d/f/h/x/y/z/
dfh.u:/d/f/h/x/y/z/v/w/u/
```


Put the macro in your bashrc or it's equivalent, and source it 
```bash
cd2(){
   qkw -gD $1
}

source ~/.bashrc
```

Move to a tagged directory using just the tag
```bash
cd2 abc
cd2 dfh.z
cd2 dfh.u
```
