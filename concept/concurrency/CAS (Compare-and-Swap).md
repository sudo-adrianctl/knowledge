## What is Compare-and-Swap?
It is a single atomic instaruction provided by modern CPUs that allows threads to update shared memory whitout acquiring locks.

CAS takes three arguments: a memory location, an expected value and a new value. It atomically compares the current value at the memory location with the expected value. If they match, it replaces the current value with the new value and returns success. If they do not match, it leaves the memory unchanged and returns failure.

The semantics in pseudocode look like this:
```
function CAS(location, expected, new):
    atomic:
        if *location == expected:
            *location = new
            return true
        else:
            return false
```
### Hardware-Level
x86/x64 it is called `CMPXCHG` (compare and exchange). 
On ARM, the equivalent is a pair of instructions: `LDREX` (load exclusive) and `STREX` (store exclusive).

When a core executes `CMPXCHG`:
1. The core signals the memory bus that it wants exclusive access to the cache line
2. Other cores invalidate their copies of that cache line (MESI protocol)
3. The comparison and conditional swap execute atomically
4. Other cores must reload the cache line if they need the value

### The ABA Problem

The ABA problem is a subtle bug that can occur with CAS-based algorithms. Here is the scenario:

1. Thread 1 reads value A from a location
2. Thread 1 is preempted (paused by OS)
3. Thread 2 changes the value from A to B
4. Thread 2 changes the value from B back to A
5. Thread 1 resumes and performs CAS, expecting A, seeing A
6. CAS succeeds, but the state has actually changed!
