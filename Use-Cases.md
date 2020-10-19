## Help-Strings | Documenting Code

`help-strings` are equivalent to doc-strings that a programmer writes to provide the end-user/developer details about the code. 

It's hard to remember all the options for code especially during development phase. **qkw** helps document them like man pages for any application or content. 

<a id="code-tmpl"></a>
Get the empty template file 

```bash
qkw -gettemplate cmd.data
vi cmd.data
```
Add the help strings as follows, given the script name is `myscript` into the template file. `myscript` could be anything from a compiled binary to high-level script. 

**Example:**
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

---
```
<a id="code-store"></a>
Add the info to your script 
```bash
qkw -C -if cmd.data
rm cmd.data
```

To retrieve the data i.e. read the help-string
```bash
qkw -gC myscript.help
```
would retrieve 
```
   -option-1 A,B,C 
   this option is used to process ...

   -options-2 O1,O2 -option-3 Z1:string Z2:string
   this option can be used to ...
```

or if you choose, put `helpstr(){qkw -tbl help -gC $1}` in bashrc and source it. The functionality remains identical by just calling `helpstr myscript.help`. In this example, the information is read from a table named _help_. This way organization and maintenance of help-strings would become easier. 

<br>

## Store `stdout`/`stderr` snapshots

The execution environment can sometimes be quirky. Saving the stdout/stderr in separate files can be tedious. If they happen to be not very long, then storing them in the cmd tables could help diagnose the issues in future and focus on something else. In case they are saved elsewhere, assuming the data is too much to store in the _value_ column, a note could be quickly added referring their path. 

Get the template file <a href="#code-tmpl">[ref]</a> and <a href="#code-store">[store]</a> some data like the one below. 

**Example:**
```
label:
nvidia.issue.1

value:
docker run --gpus all nvidia/cuda:10.0-base nvidia-smi

docker: Error response from daemon: OCI runtime create failed: 
container_linux.go:346: starting container process caused "process_linux.go:449: 
container init caused \"process_linux.go:432:
running prestart hook 0 caused \\\"error running hook: exit status 1, stdout: , 
stderr: nvidia-container-cli: detection error: driver error: failed to process request\\\\n\\\"\"": unknown.
ERRO[0000] error waiting for container: context canceled 

expl:
Ref: https://github.com/NVIDIA/nvidia-docker/issues/1114
```


