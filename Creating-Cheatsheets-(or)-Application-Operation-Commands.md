Modern backend applications have a plethora of options, and variations. Be it _executing_, _testing_, or _storing_ a collection of settings quickly may not be trivial especially. And, having a _help-string_ attached to the script goes a long way in recalling what is to be done. 

Consider two backend applications:

* kubernetes


```bash
# Create a table named _cheatsheet_
qkw -C -cT cheatsheet

# Add the table to the default config file
qkw -getconfig 

# or create a custom config file
qkw -setconfig <config>

# get the template file
qkw -gettemplate kubernetes.data

```

Open the `kubernetes.data` with your favorite editor and start adding _Kubernetes_ specific commands: official cheatsheet [[url]](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

```
label:
kbl.C1

value:
kubectl logs -l name=L1 -c C1; 
kubectl logs -l name=L2 -c C1;
kubectl logs -l name=L2 -c C2;

expl:
dump logs from container C1

---

```

```bash
# Insert the data
qkw -C -if kubernetes.data

# Start using the tags
rfs kbl.C1
```


`WORK_IN_PROGRESS`
