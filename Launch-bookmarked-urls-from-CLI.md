Bookmarks are stored in a separate table which could be passed to a macro to launch from the user's browser of choice. Follow the steps below 

Create a table named _myurls_
```bash
qkw -C -cT myurls
```

Sore the URLs them in the table _myurls_. Note that, this table is not added to configuration file
```bash
qkw -tbl myurls -iC gg:"www.google.com"
qkw -tbl myurls -iC ys1:"https://youtu.be/q0hyYWKXF0Q"
qkw -tbl myurls -iC gi:"images.google.com"
qkw -tbl myurls -iC gn:"news.google.com"
```

Add a shell macro to _~/.bashrc_ launch and source it
```bash
cf(){
  google-chrome  `qkw -tbl myurls -gC $1` &
}

source ~/.bashrc
```

Launch some url from CLI
```bash
cf ys1
cf gn
cf gi
```                           
In case a user has custom server sessions with environment specific URLs, this approach helps store your tags in the appropriate tables without having to bind them to the operating system specific browser while simultaneously offering the ability to search.
Eg:
```
localhost:2021/x/y/z, may be a url that's used for testing some application or REST API endpoints
```

While most browsers have the bookmark feature that could be used as well, the proposed method is yet another way to launch from CLI.
 
                           
                           
                           
<span style="background-color:blue;">Lorem ipsum...</span>
<p style="color:MediumSeaGreen;">Ut wisi enim...</p>