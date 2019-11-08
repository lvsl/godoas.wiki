# Dev Journal

## Relevant readings

### Set UID
Setuid programs have a long history and generally considered badly designed.

Couple of articles referenced on wikipedia that go into some details of the issue, a bit outdated:
* [Setuid Demystified](http://www.cs.berkeley.edu/~daw/papers/setuid-usenix02.pdf)
* [Revising Setuid Demystified](http://www.eecs.berkeley.edu/~daw/papers/setuid-login08b.pdf)

Main points are:
* (uid, euid, suid) - three identities available for manipulation
* Mind Linux's `CAP_SETUID` capabilities
* Aux groups inherited work differently
* `setuid` is not cross platform, use [setresuid(2)](http://man7.org/linux/man-pages/man2/setresuid.2.html)
* On Linux (uid, euid, suid) are per-thread
* GCC implementation of `setuid` is [crazy](https://github.com/bminor/glibc/blob/master/nptl/allocatestack.c#L1050)
* Musl implementation is [better](https://github.com/bminor/musl/blob/master/src/unistd/setxid.c#L12)