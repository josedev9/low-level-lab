-Werror=unused-parameter not the same as uninitialized variable, it means unused and populated by OS with garbage, need to remember
Two analyzers runned Undefined Behavior Sanitizer, for C syntax, and Address Sanitizer which focuses in addresses integrity, line 5 fails with an undefined behavior problem based on UBS output, cannot write onto unasigned memory addresses

Three tipes of variables:
    1. Automatic->Normal variables declared inside of functions, without the use of the `static` word. Gone when outside of function's scope. Memory is not persistent.
    2. Static, global and declared as static, live for the entirety of the programs lifetime, C promises initializing to 0 by default, even if the user doesn't explicitly does this.
    3. Allocated, malloc and free variables, live in the heap.

The -fsanitize=address,undefined flag checks for memory sanitation, without address the printf lines run seamlessly. Interestingly the memory before the printf is 02 00 00 00  00 1d 53 6f and after, 02 00 00 00  08 00 00 00, so the assignment basically smashed the 5th byte in this case, affecting whoever was owning that memory address.

Stack canary bytes, two per program, once when it is created %fs:0x28
Step 1, program start (once per run). The kernel hands every new process a few random bytes. Before main runs, the C library takes 8 of them, sets the lowest byte to 00, and keeps the result as the reference canary. It's stored in a per-thread area that the CPU reaches through a special register, fs. On x86-64 it sits at a fixed spot written %fs:0x28. Every run gets a new random value, which is why an attacker can't just guess it.

Step 2, entering a protected function (every call). The compiler adds two instructions at the very top: read the reference value from %fs:0x28, then write a copy of it into this function's stack frame, between the local arrays and the saved return address. That copy is the 8 bytes you overwrote.

Step 3, leaving it. The step you already understand: compare the copy in the frame with %fs:0x28, and call __stack_chk_fail if they differ.

Stack canary lifecycle (x86-64, GCC -fstack-protector)

Startup: before main, the C library takes random bytes from the kernel, sets the lowest byte to 00, and stores the result at %fs:0x28 (a per-thread area).
Entry: the function reads that value into rax and writes it to -0x8(%rbp), the 8 bytes between arr and the saved return address.
Exit: it loads the copy into rdx, subtracts %fs:0x28, and if the result isn't zero it calls __stack_chk_fail, which ends the process with SIGABRT.
Why the 00: string functions like strcpy stop at a 00 byte, so they can't copy past the canary or leak it.
