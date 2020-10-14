## Help-Strings | Documenting Code

`help-strings` are equivalent to doc-strings that a programmer writes to provide the end-user/developer details about the code. 

It's hard to remember all the options for code especially during development phase. **qkw** helps document them like man pages. 

```bash
qkw -gettemplate cmd.data
vi cmd.data
```
Add the help strings as follows, given the script name is `myscript` into the template file. `myscript` could be anything from a compiled binary to high-level script. 

```
label:
myscript.help

value:
   -option-1 A,B,C 
   this option is used to process ...

   -options-2 O1,O2 -option-3 Z1:string Z2:string
   this option can be used to ...

expl:
help for myscript located at
/dir/thats/too/far/myscript.sh

```
Add the info to your script
```bash
qkw -C -if cmd.data
rm cmd.data
```

To retrieve the data i.e. read the help-string
```bash
qkw -gC myscript.help
```