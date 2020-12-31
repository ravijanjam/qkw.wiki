
* `31-12-2020_01` : Adding data that has a column with -iC is incorrectly identified as a tag

Eg: The colon within quotes is the problem 
```bash
qkw -iC tag:"something a:b"
```
