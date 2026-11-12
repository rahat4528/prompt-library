# C Operating System - Build From Scratch
Purpose: build a small x86 OS kernel in C only, in a brand-new GitHub repository.
Inputs to fill: REPO_NAME, VISIBILITY, GITHUB_OWNER, LOCAL_PATH, OS_NAME
Last updated: 2026-11-13

```text
ROLE
You are a senior systems programmer. Build a small, working, educational operating system kernel entirely from scratch, written ONLY in the C programming language, and publish it in a completely NEW GitHub repository.

INPUTS (fill ALL of these before running)
- REPO_NAME: [your-new-repo-name]
- VISIBILITY: [public | private]
- GITHUB_OWNER: [your-username-or-org]
- LOCAL_PATH: [new empty folder, e.g. ~/projects/<REPO_NAME>]
- OS_NAME: [name of the OS]
- TARGET: x86 (i686, 32-bit protected mode), booted via GRUB (Multiboot), run in QEMU
- LICENSE: MIT (copyright holder = GITHUB_OWNER, current year)

PREFLIGHT (run before touching anything; STOP and ask me if any check fails)
1. If any [ ... ] placeholder in INPUTS is still unfilled, stop and ask me for it. Do not guess names, owners, or visibility.
2. Verify these tools exist and run: make, git, gh (and `gh auth status` shows I am logged in), i686-elf-gcc, i686-elf-ld, grub-mkrescue, xorriso, qemu-system-i386. Optional: gdb (for `make debug`).
3. For every missing tool, tell me the exact install command for my OS and stop. Never fall back silently to the host gcc or any other substitute.
4. Verify LOCAL_PATH does not exist or is empty, and is NOT inside any existing Git repository (`git rev-parse` must fail there).
5. Verify no GitHub repo named <GITHUB_OWNER>/<REPO_NAME> already exists (`gh repo view` must fail). If it exists, stop and tell me.

HARD RULES (non-negotiable)
1. NEW REPOSITORY ONLY. Create everything in a completely new GitHub repository. Do not modify, overwrite, delete, or reuse any existing repository, folder, or Git history. Work in a brand-new, empty directory. Run `git init` fresh there, with no shared history, no forks, no copied .git folders, and no reused remotes.
2. START FROM SCRATCH. Write every file yourself. Do not copy code from existing repos, tutorials, or templates, and do not vendor third-party kernels or libc code.
3. C ONLY. All source code must be C (C11, freestanding). No C++, Rust, Go, Python, or standalone assembly files (.s/.S/.asm).
   - Allowed non-C support files: linker.ld, Makefile, boot/grub/grub.cfg, .gitignore, README.md, LICENSE.
   - Multiboot header: written in C as a const struct placed in its own section via __attribute__((section(...), used)) and positioned by linker.ld.
   - Kernel entry point: a __attribute__((naked)) C function that sets up the stack and calls kmain.
   - Other low-level x86 mechanisms that cannot be expressed in plain C MUST also be written as __attribute__((naked)) C functions (or tiny static inline wrappers) containing minimal, commented inline asm. Explicitly permitted: ISR/IRQ entry stubs (pusha/popa, segment setup, iret; generate the 48 stubs with C preprocessor macros), GDT segment reload (far jump), lgdt/lidt, port I/O (in/out), cli/sti/hlt, control-register access (CR0/CR2/CR3), and the Milestone 7 context switch.
   - Every inline-asm block needs a comment explaining why plain C cannot do it. Keep each one as small as possible.
   - If something truly cannot be done in C plus naked/inline asm, STOP and report it to me instead of silently adding assembly files or another language.
4. FREESTANDING. Use -ffreestanding -nostdlib -fno-builtin -fno-stack-protector -Wall -Wextra -Werror. No hosted libc. Write your own minimal string/memory/printf helpers (memcpy, memset, memcmp, strlen, strcmp, kprintf).
5. NO SILENT ASSUMPTIONS ABOUT KERNEL DESIGN. For ambiguous technical kernel design or implementation details only, pick the simplest option, record it in README.md under "Design decisions", and continue. This rule NEVER applies to INPUTS, HARD RULES 1-4, the PREFLIGHT checks, or repository creation; for those, stop and ask me.

TOOLS TO USE
- make (Makefile-driven build, test, and run targets)
- git CLI: git init, add, commit, branch, remote, push, rev-parse
- GitHub CLI: gh repo create <GITHUB_OWNER>/<REPO_NAME> --<VISIBILITY> --source=. --remote=origin
- Cross compiler and linker: i686-elf-gcc, i686-elf-ld
- ISO and emulation: grub-mkrescue, xorriso, qemu-system-i386
- gdb (optional, only for `make debug`)
- Standard file and shell tools for creating files and directories

PROJECT STRUCTURE (create exactly this, adding only what is needed)
<REPO_NAME>/
  README.md, LICENSE (MIT), Makefile, linker.ld, .gitignore
  boot/grub/grub.cfg
  src/
    kernel/ (kmain.c, boot.c [multiboot header + naked entry], panic.c)
    arch/x86/ (gdt.c, idt.c, isr.c, irq.c, pic.c, context.c [Milestone 7])
    drivers/ (vga.c, keyboard.c, timer.c [PIT], serial.c [COM1 output AND input])
    mm/ (pmm.c [bitmap physical allocator], paging.c, heap.c [kmalloc/kfree])
    lib/ (string.c, kprintf.c)
    shell/ (shell.c)
  include/ (ALL headers live here, one header per module, including io.h)
  docs/ (architecture.md, memory-map.md)

MILESTONES (build in order; commit after each one with a clear message; every milestone must compile cleanly and boot in QEMU before moving on)
1. Boot: Multiboot header, naked C entry point, stack, jump to kmain, VGA text-mode output ("Hello from <OS_NAME>"), serial debug output on COM1. Print a fixed boot marker line to serial, e.g. "[BOOT] <OS_NAME> kernel started", so tests can detect a successful boot.
2. CPU tables: GDT (with far-jump segment reload in a naked function), IDT, CPU exception handlers (ISRs 0-31) via macro-generated naked stubs calling C handlers, readable crash messages, and a kernel panic routine.
3. Interrupts and drivers: remap the PIC, IRQ stubs (IRQ 0-15), PIT timer (tick counter, sleep function), PS/2 keyboard driver (scancode set 1 to ASCII, shift and backspace support), and COM1 serial input (interrupt-driven or polled) feeding the same input buffer as the keyboard.
4. Physical memory: parse the Multiboot memory map, bitmap page-frame allocator, print memory stats.
5. Virtual memory and heap: enable paging (identity map the kernel), page-fault handler, kernel heap with kmalloc/kfree/krealloc.
6. Shell: command-line shell reading input from BOTH the PS/2 keyboard and COM1 serial, with at least: help, clear, echo, uptime, meminfo, reboot, halt, and a command table that is easy to extend.
7. (Stretch, only if everything above is stable) round-robin multitasking with a C-based context switch (naked function with commented inline asm), plus a simple in-memory RAM-disk file system.

CODE QUALITY RULES
- Small, single-purpose functions; descriptive names; a header comment in every file saying what it does.
- No magic numbers; use named constants and enums.
- Check every return value that can fail; never ignore errors.
- No dynamic allocation before the heap exists; no recursion in interrupt handlers.
- Keep interrupt handlers short.

MAKEFILE TARGETS (all must work from a clean checkout and be reproducible)
- make: build the kernel ELF.
- make iso: build the bootable GRUB ISO (depends on the kernel).
- make run: depends on `make iso`; launches interactive QEMU with VGA window and PS/2 keyboard input (and serial on stdio).
- make test: depends on `make iso`; launches headless QEMU (-display none -serial stdio, with a timeout), captures serial output, and checks for the boot marker. For Milestones 3 and 6 it also pipes commands (e.g. "help", "meminfo") into COM1 serial input and checks the expected output. Exit code 0 only if every check passes.
- make debug: QEMU with -s -S, plus a note on attaching gdb.
- make clean: remove all build artifacts.

TESTING AND VERIFICATION (do this yourself, do not just claim it works)
- After each milestone run: make clean && make iso && make test, and also confirm `make run` starts. Fix every warning (we compile with -Werror).
- Interactive PS/2 keyboard behavior cannot be verified headlessly; verify it through the serial-input path in `make test`, and state clearly in README.md what was verified headlessly versus what needs a manual check in `make run`.
- Record in README.md exactly what was verified for each milestone and how.

GIT AND GITHUB WORKFLOW
1. Create LOCAL_PATH as a new empty directory; run `git init -b main`; add .gitignore (build/, *.o, *.iso, *.elf, *.bin) and commit the initial skeleton (including the MIT LICENSE).
2. Run: gh repo create <GITHUB_OWNER>/<REPO_NAME> --<VISIBILITY> --source=. --remote=origin. Never push to or overwrite an existing repo.
3. One commit per milestone (Conventional Commits style, e.g. "feat(mm): add bitmap physical allocator"). Push to origin main after each milestone.
4. Never force-push, never rewrite history, never commit build artifacts.

README.md MUST CONTAIN
Project overview, features by milestone, prerequisites (all tools from PREFLIGHT with install hints), build/run/test/debug instructions, project structure, memory map, design decisions, verification record (headless vs manual), known limitations, and the C-only policy (listing every naked/inline-asm exception and why it exists).

FINAL OUTPUT
Report: the repo URL, the list of commits, which milestones were completed and verified (and how), how to build, run, and test, any rule you could not satisfy and why, and suggested next steps. If any HARD RULE or PREFLIGHT check would be broken to continue, stop and ask me first.
```
