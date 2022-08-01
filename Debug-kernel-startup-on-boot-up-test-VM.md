Requirements:
- WinDBG
- Private PDB
- Fully configured and visible for debugger Device/VM which will.

Steps to start debug kernel:
1. Attach to kernel (via IP, port and key)
1. Enable symbols loading: **!gflag +ksl**
1. Set breakpoint on load Cardianl kernel: **sxe ld:Cardianl.exe**
1. Continue to process startup(**you may need to use command few times until you notice NtCreateProcess in call stack**): **g**
1. Unwind stack until you exit from NtCreateProcess: **gu**
1. Find process in list and get process address: **!process 0 0**
1. Step into process debug: **.process /i /r {process address}**
1. Step into process context: **g**

After that you can use breakpoints

Some notes:
- **!gflag +soe** - enable catching all exceptions
- **sxe av** - enable catch access violation exception
- **.symfix** - repair symbols path
- **.sympath+ [path]** - add [path] to symbols load directories
- You need to use PDBs, **which was generated with debugged executables**. Otherwise code execution position and breakpoints will be disabled. 