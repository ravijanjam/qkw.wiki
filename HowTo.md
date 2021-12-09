**Write all content from directory table to a file and make changes globally**
```bash

# step-1
# write all directory aliases to file
qkw -wfA /tmp/dir.data

# step-2
# inplace edit the file with the regex
sed -i /<old-regex>/<new-regex>/g /tmp/dir.data

```