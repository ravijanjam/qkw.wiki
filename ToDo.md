* `06-10-2021_02` : Separate out lists of accessible/inaccessible directories `qkw -cDA`

* `06-10-2021_01` : Entries per table, and a better message `qkw -lTA`, also remove redundancy


* `31-12-2020_01` : Adding data that has a column with -iC is incorrectly identified as a tag

Eg: The colon within quotes is the problem 
```bash
qkw -iC tag:"something a:b"
```
