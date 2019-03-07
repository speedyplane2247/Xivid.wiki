# Here is a list of kernel errors.
## 93
93 usually means that something is trying to tell the kernel that the hypervisor isn't running, but the forced sysCall to it returns that it does exist.
## 100
100 usually means that a KEXT that is trying to be loaded isn't signed by the hypervisor, so it cannot run.