## What is a Linux Container?
A linux container is a combination of following components that are exposed by
the linux kernel to the linux user -
* __Linux Process(es)__
* __Linux Namespaces__ - provides environment for the process(es) running inside
  the container such as isolated network stack, isolated users
* __Linux Capabilities__ - Defines privileges of the process(es) running inside the
  container such as whether they are allowed to modify the network stack or a mount
  point
* __Linux Cgroups__ - Limits use of resources by the process(es) running inside the
  container

```
The fact is that containers don't exist, they are made up.
There is no such thing as a "linux container" in the kernel.
A container is a userland concept.
```

## References
* http://crosbymichael.com/creating-containers-part-1.html
