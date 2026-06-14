# Chapter 35 — Debugging

## Learning Objectives
- Use GDB and LLDB effectively for C++ debugging
- Set breakpoints, watchpoints, and conditional breaks
- Debug multi-threaded programs
- Inspect core dumps
- Use IDE debuggers and debug adapters

---

## GDB Quick Reference

```bash
# Compile with debug info (no optimisation for clean debugging):
g++ -std=c++20 -g -O0 program.cpp -o program

# Launch:
gdb ./program
gdb --args ./program arg1 arg2
gdb -p <pid>                    # attach to running process
gdb ./program core              # post-mortem from core dump

# Core dumps:
ulimit -c unlimited             # enable core dumps
echo 1 > /proc/sys/kernel/core_uses_pid
```

### Essential GDB Commands

```
# Execution control:
run [args]          # r  — start the program
continue            # c  — resume execution
next                # n  — step over (one source line, skip calls)
step                # s  — step into (enter called functions)
nexti               # ni — next machine instruction
stepi               # si — step one machine instruction
finish              # fi — run until function returns
until <line>            — run until line N in current function
return [value]          — return from current function immediately
kill                    — kill the process

# Breakpoints:
break main              # b  — break at function
break file.cpp:42       # b  — break at line
break *0x401234         # b  — break at address
tbreak main             # temporary breakpoint (auto-deleted after first hit)
rbreak ^MyClass::       # break on all methods matching regex
info breakpoints        # i b — list all breakpoints
delete 3                # d 3 — delete breakpoint 3
disable 2               # disable breakpoint 2
enable 2                # re-enable
condition 1 x > 5       # conditional: break 1 only when x > 5
ignore 2 10             # ignore breakpoint 2 the next 10 hits

# Watchpoints (break when memory changes):
watch x                 # break when x is written
rwatch x                # break when x is read
awatch x                # break when x is read or written

# Inspecting state:
print x                 # p  — print value of expression
print *ptr              # p  — dereference pointer
print arr[0]@5          # print 5 elements from arr[0]
display x               # auto-print x on every stop
info locals             # all local variables
info args               # function arguments
backtrace               # bt — call stack
backtrace full          # bt full — locals at each frame
frame 2                 # f  — switch to frame 2
up / down               # move up/down the call stack
list                    # l  — show source around current line
list 42                 # show around line 42
disassemble             # disas — show assembly for current function
x/10xb addr             # examine 10 bytes at addr as hex

# Multi-thread debugging:
info threads            # list all threads
thread 3                # switch to thread 3
thread apply all bt     # print backtrace for all threads
set scheduler-locking on # single-step only current thread
```

### GDB Python Scripting (Pretty Printers)

```python
# ~/.gdbinit — load standard pretty printers for STL types
python
import sys
sys.path.insert(0, '/usr/share/gcc/python')
from libstdcxx.v6.printers import register_libstdcxx_printers
register_libstdcxx_printers(None)
end

# Now 'p v' on a std::vector shows: std::vector of length 3, capacity 4 = {1, 2, 3}
```

---

## LLDB Quick Reference

```bash
lldb ./program
lldb -- ./program arg1 arg2
lldb -p <pid>

# Process:
process launch          # run
process continue        # c
process kill

# Stepping:
thread step-over        # n — next
thread step-in          # s — step
thread step-out         # finish

# Breakpoints:
breakpoint set --file main.cpp --line 42   # b main.cpp:42
breakpoint set --name main                 # b main
breakpoint set --name "MyClass::method"
breakpoint list
breakpoint delete 1

# Inspect:
frame variable          # print locals (like GDB's info locals)
p x                     # print expression
bt                      # backtrace
frame select 2          # switch frame
thread list             # list threads
thread select 3         # switch thread
```

---

## Debugging Multi-Threaded Programs

```bash
# GDB thread debugging:
(gdb) info threads
  Id   Target Id         Frame
* 1    Thread 0x... (LWP 1234)   main () at main.cpp:10
  2    Thread 0x... (LWP 1235)   worker () at worker.cpp:25
  3    Thread 0x... (LWP 1236)   __pthread_cond_wait () from ...

(gdb) thread 2                   # switch to thread 2
(gdb) bt                         # see thread 2's stack
(gdb) thread apply all bt full   # all threads, all frames, all locals

# Deadlock investigation:
(gdb) thread apply all bt        # find threads blocked on mutex_lock
```

---

## Core Dump Analysis

```bash
# Generate core dump on crash:
ulimit -c unlimited
./program           # crashes → generates core or core.<pid>

# Analyse:
gdb ./program core.12345
(gdb) bt            # where did it crash?
(gdb) info registers
(gdb) frame 0
(gdb) info locals
```

---

## Debugging Tips

```cpp
// 1. Break on std::terminate (crashes from noexcept violations):
(gdb) catch throw               // break on any throw
(gdb) catch terminate           // break on std::terminate

// 2. Debug release builds (harder but sometimes necessary):
g++ -O2 -g -fno-omit-frame-pointer program.cpp

// 3. ASAN + GDB: set ASAN_OPTIONS=abort_on_error=1 to get stack at crash
ASAN_OPTIONS=abort_on_error=1 gdb ./program

// 4. Debug assert: custom assert that breaks to debugger
#define DEBUG_ASSERT(cond) \
    do { if (!(cond)) { __builtin_trap(); } } while(0)
```

---

## Summary
- `g++ -g -O0`: debug symbols + no optimisation for clean stepping
- GDB: `b`, `r`, `n`, `s`, `c`, `p`, `bt`, `info locals` — master these 8 commands
- Watchpoints: break when a specific memory location is read/written
- `thread apply all bt`: essential for deadlock/race debugging
- Core dumps: `ulimit -c unlimited` + `gdb ./program core`
- ASan + GDB: `abort_on_error=1` gets you a stack trace at the exact crash point
