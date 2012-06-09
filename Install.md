
Installing IMQ has two parts:

1. installing the kernel part (ie. IMQ driver and IMQ netfilter module): patching, compiling and installing the kernel
2. installing the userspace part (ie. iptables with IMQ support): patching, compiling and installing iptables
 
Lets begin.
-----------
**Installing IMQ support in the kernel **

What you will need: 
 1. a recent kernel source (we recommend to use the last stable version);
 2. the latest IMQ patch for the given kernel version;
 3. stuff needed for compiling the kernel; you can install with your distribution's package manager
 4. you have to be able to configure, compile and install a kernel by yourself before attempting to install IMQ
 