# m1n1: A Code Walkthrough

*2026-03-01T06:24:24Z by Showboat 0.6.1*
<!-- showboat-id: 86a88a60-5106-4841-975a-2b4a283c0d22 -->

m1n1 is a bootloader and experimentation platform for Apple Silicon Macs, developed as the foundation of the Asahi Linux project. It sits at the very bottom of the software stack: Apple's iBoot firmware loads m1n1 directly, and m1n1 then initializes hardware and hands off to Linux (or runs a proxy that lets a host machine control the device over USB/UART).

This walkthrough traces the complete path from the first instruction executed through to handing control to a Linux kernel. The code is a mix of AArch64 assembly, C, and Rust, targeting Apple M-series chips.

## The Binary Layout

Before looking at any code, it helps to understand the shape of the m1n1 binary. The linker script `m1n1.ld` builds a Mach-O file (Apple's native executable format) that iBoot can load, while also generating a flat raw binary for newer firmware.

```bash
grep -n 'SECTIONS\|_payload_start\|_stack_bot\|_bss_start\|ENTRY\|_va_base\|_max_payload' m1n1.ld
```

```output
1:ENTRY(_start)
4:_va_base = 0xFFFFFE0007004000;
9:_max_payload_size = 64*1024*1024;
22:SECTIONS {
112:        QUAD(_max_payload_size); /* vmsize */
114:        QUAD(_max_payload_size); /* filesize */
173:        _bss_start = .;
182:        PROVIDE(_stack_bot_el3 = .);
186:        PROVIDE(_stack_bot = .);
191:    _payload_start = .;
192:    _payload_end = . + _max_payload_size;
261:_va_off = _va_base - _base;
```

The linker script reveals the memory map of the binary:

- Entry point: `_start` (the very first instruction)
- A fake virtual base of `0xFFFFFE0007004000` is used for the Mach-O headers so that iBoot sees the expected address space, but the code is actually position-independent and runs at whatever physical address iBoot loads it to
- After BSS and the two stacks (EL1 and EL3), `_payload_start` marks where m1n1 ends and the concatenated payload begins
- The Mach-O segment named `PYLD` reserves up to 64 MiB of space for payloads, which are simply cat-appended after the m1n1 binary

This concatenation trick is key to m1n1's design: `cat m1n1.bin Image.gz apple.dtb > boot.bin` is all it takes to produce a bootable image.

## Stage 1: The Assembly Entry Point (src/start.S)

The very first code that runs is in `src/start.S`. It must accomplish several things before any C can run: print a minimal debug string so developers know something is alive, set up a stack, apply position-independence relocations, and drop from EL3 to EL1 if needed.

```bash
sed -n '21,107p' src/start.S
```

```output
.globl _vectors_start
_vectors_start:

    mov x9, '0'
    b cpu_reset
    .align 7
    mov x9, '1'
    b exc_unk
    .align 7
    mov x9, '2'
    b exc_unk
    .align 7
    mov x9, '3'
    b exc_unk
    .align 7
    b _v_sp0_sync
    .align 7
    b _v_sp0_irq
    .align 7
    b _v_sp0_fiq
    .align 7
    b _v_sp0_serr
    .align 7
    b _v_sp0_sync
    .align 7
    b _v_sp0_irq
    .align 7
    b _v_sp0_fiq
    .align 7
    b _v_sp0_serr
    .align 7
    mov x9, 'p'
    b exc_unk
    .align 7
    mov x9, 'q'
    b exc_unk
    .align 7
    mov x9, 'r'
    b exc_unk
    .align 7
    mov x9, 's'
    b exc_unk
    .align 7

.globl _start
.type _start, @function
_start:
    mov x19, x0

    mov w0, 'm'
    bl debug_putc

    adrp x1, _stack_bot
    mov sp, x1

    mov w0, '1'
    bl debug_putc

    ldr x2, [sp, #-8]

    mov w0, 'n'
    bl debug_putc

    adrp x0, _base
    mov x20, x0
    adrp x1, _rela_start
    add x1, x1, :lo12:_rela_start
    adrp x2, _rela_end
    add x2, x2, :lo12:_rela_end
    bl apply_rela

    mov w0, '1'
    bl debug_putc
    mov w0, 0xd /* '\r', clang compat */
    bl debug_putc
    mov w0, '\n'
    bl debug_putc
    bl pan_fixup

    mrs x8, CurrentEL
    cmp x8, #0xc
    beq start_el3

    mov x0, x19
    mov x1, x20
    bl _start_c
    b .
```

The file opens with the ARM64 **exception vector table** at `_vectors_start`. ARM64 requires this table to be 2 KiB aligned (hence `.align 11`) and each of the 16 entries is 128 bytes apart (hence `.align 7`). The first entry is the reset handler; the rest are various exception and interrupt vectors.

`_start` itself is the real entry point (registered in the Mach-O headers and in the EL3 reset vector). It does four things in sequence, emitting a debug character to a hard-coded early UART after each step so that even the most broken systems can show partial progress on a logic analyser:

1. **Save boot args** — iBoot passes a pointer to a `boot_args` struct in `x0`; that is immediately preserved in the callee-saved `x19`.
2. **Stack** — `_stack_bot` (defined in the linker script after BSS) becomes the initial stack pointer.
3. **Relocations** — `apply_rela()` walks the `.rela.dyn` section and patches every `R_AARCH64_RELATIVE` entry so that all absolute pointers reflect the actual load address instead of the link address. This is the standard PIC (position-independent code) mechanism.
4. **EL check** — if running at EL3 (the firmware security level), the code sets up a second, smaller EL3 stack and uses `eret` to drop to EL1 before calling the C entry `_start_c`.

```bash
sed -n '196,224p' src/start.S
```

```output
.globl debug_putc
.type debug_putc, @function
debug_putc:
#ifdef EARLY_UART_BASE
    ldr x1, =EARLY_UART_BASE

1:
    ldr w2, [x1, UTRSTAT]
    tst w2, #2
    beq 1b
    str w0, [x1, UTXH]
#endif
    ret

.globl reboot
.type reboot, @function
reboot:
    mrs x8, id_aa64pfr0_el1
    tst w8, 0xf00
    beq 1f
    mrs x0, CurrentEL
    cmp x0, #8
    beq 1f
    hvc #0
1:
    bl wdt_reboot
    b .

.pool
```

`debug_putc` is the lowest-level output primitive: it polls the transmit-ready bit of a hard-coded UART base address (set at compile time via `EARLY_UART_BASE`) and then writes the character. If no UART base is defined it compiles to just a `ret`, making it a no-op on production builds. This is what prints the famous `m1n1\r\n` string before any driver is initialised.

`reboot` is the last-resort recovery function. It checks whether the CPU supports EL2 and if we are not already at EL2, then issues an `hvc #0` hypercall to get the hypervisor (iBoot) involved; otherwise it falls through to `wdt_reboot` which tickles the Apple Watchdog Timer to force a hardware reset.

## Stage 2: C Startup (src/startup.c)

After relocations are applied and we are in EL1, control passes to `_start_c`. This is the first real C function and it bridges the raw hardware world with the rest of the bootloader.

```bash
sed -n '161,212p' src/startup.c
```

```output
void _start_c(void *boot_args, void *base)
{
    UNUSED(base);
    u32 cpu_id = 0;

    memset64(_bss_start, 0, _bss_end - _bss_start);
    boot_args_addr = (u64)boot_args;
    memcpy(&cur_boot_args, boot_args, sizeof(cur_boot_args));

    adt =
        (void *)(((u64)cur_boot_args.devtree) - cur_boot_args.virt_base + cur_boot_args.phys_base);

#ifndef BRINGUP
    int node = adt_path_offset(adt, "/cpus");
    if (node >= 0) {
        ADT_FOREACH_CHILD(adt, node)
        {
            const char *state = adt_getprop(adt, node, "state", NULL);
            if (!state)
                continue;
            if (strcmp(state, "running") == 0)
                if (ADT_GETPROP(adt, node, "cpu-id", &cpu_id) == sizeof(cpu_id))
                    break;
        }
    }
#endif

    if (in_el2())
        msr(TPIDR_EL2, cpu_id);
    else
        msr(TPIDR_EL1, cpu_id);

    int ret = uart_init();
    if (ret < 0) {
        debug_putc('!');
    }

    uart_puts("Initializing");
    get_device_info();

    printf("CPU init (MIDR: 0x%lx smp_id:0x%x)...\n", mrs(MIDR_EL1), smp_id());
    init_cpu();
    printf("\n");

    printf("boot_args at %p\n", boot_args);

    dump_boot_args(&cur_boot_args);
    printf("\n");

    exception_initialize();
    m1n1_main();
}
```

`_start_c` does the following in order:

1. **Zero BSS** — `memset64` clears the BSS segment (uninitialized globals) before any C global is accessed.
2. **Copy and decode boot_args** — iBoot provides a `boot_args` struct at a virtual address. Because the MMU may not be configured as m1n1 expects, the code converts the virtual pointer to a physical one using the `virt_base`/`phys_base` fields inside the struct and saves a local copy.
3. **Locate the Apple Device Tree (ADT)** — The same pointer arithmetic is used to find the ADT embedded in the boot args; this is needed before UART is up, since `uart_init` itself reads ADT registers.
4. **Identify the boot CPU** — The ADT `/cpus` subtree is walked to find which CPU is marked `running`; the ID is stored in `TPIDR_EL1` (or EL2) so that the SMP layer can later tell cores apart without any global state.
5. **UART** — `uart_init()` sets the baud rate and enables the serial port so that `printf` works.
6. **CPU init** — `init_cpu()` (from `chickens_*.c`) applies all the Apple-specific CPU errata workarounds for the current chip revision.
7. **Exception vectors** — `exception_initialize()` installs the C-level exception handler table.
8. **Hand off** — `m1n1_main()` is called.

```bash
sed -n '30,62p' src/startup.c
```

```output
void apply_rela(uint64_t base, struct rela_entry *rela_start, struct rela_entry *rela_end)
{
    struct rela_entry *e = rela_start;

    while (e < rela_end) {
        switch (e->type) {
            case R_AARCH64_RELATIVE:
                *(u64 *)(base + e->off) = base + e->addend;
                break;
            default:
                debug_putc('R');
                debug_putc('!');
                while (1)
                    ;
        }
        e++;
    }
}

extern uint32_t _v_sp0_sync[], _v_sp0_irq[], _v_sp0_fiq[], _v_sp0_serr[];
void pan_fixup(void)
{
    if (supports_pan())
        return;

    /* Patch msr pan, #0 to nop */
    _v_sp0_sync[0] = 0xd503201f;
    _v_sp0_irq[0] = 0xd503201f;
    _v_sp0_fiq[0] = 0xd503201f;
    _v_sp0_serr[0] = 0xd503201f;

    sysop("isb");
}
```

`apply_rela` handles ELF RELA relocations. Each entry describes one absolute pointer in the binary: the loader adds the actual load `base` to the stored `addend` and writes the result to `base + offset`. Only `R_AARCH64_RELATIVE` entries are expected; anything else prints `R!` to the early UART and hangs — a very deliberate fail-fast strategy.

`pan_fixup` deals with a CPU feature mismatch. The exception handlers use the `msr pan, #0` instruction (Privileged Access Never — a security feature that prevents the kernel from accidentally reading user memory). Older Apple Silicon revisions do not implement PAN. On those chips, `pan_fixup` overwrites the first instruction of each SP0 exception handler with a NOP (`0xd503201f`) at runtime, then issues an ISB to flush the instruction cache.

## Stage 3: Main Initialization (src/main.c)

`m1n1_main()` is where the bootloader really wakes up. It orchestrates the full hardware initialization sequence before deciding what to do next.

```bash
sed -n '141,209p' src/main.c
```

```output
void m1n1_main(void)
{
    printf("\n\nm1n1 %s\n", m1n1_version);
    printf("Copyright The Asahi Linux Contributors\n");
    printf("Licensed under the MIT license\n\n");

    printf("Running in EL%lu\n\n", mrs(CurrentEL) >> 2);

    firmware_init();

    heapblock_init();

#ifndef BRINGUP
    if (supports_gxf())
        gxf_init();
    mcc_init();
    mmu_init();
    aic_init();
#endif
    wdt_disable();
#ifndef BRINGUP
    pmgr_init();
#ifdef USE_FB
    display_init();
    // Kick DCP to sleep, so dodgy monitors which cause reconnect cycles don't cause us to lose the
    // framebuffer.
    display_shutdown(DCP_SLEEP_IF_EXTERNAL);
    // On idevice we need to always clear, because otherwise it looks scuffed on white devices
    fb_init(!is_mac);
    fb_display_logo();
#ifdef FB_SILENT_MODE
    fb_set_active(!cur_boot_args.video.display);
#else
    fb_set_active(true);
#endif
#endif

    cpufreq_fixup();
    sep_init();
#endif

    printf("Initialization complete.\n");

    run_actions();

    if (!next_stage.entry) {
        panic("Nothing to do!\n");
    }

    printf("Preparing to run next stage at %p...\n", next_stage.entry);

    nvme_shutdown();
    exception_shutdown();
#ifndef BRINGUP
    usb_iodev_shutdown();
    display_shutdown(DCP_SLEEP_IF_EXTERNAL);
#ifdef USE_FB
    fb_shutdown(next_stage.restore_logo);
#endif
    mmu_shutdown();
#endif

    printf("Vectoring to next stage...\n");

    next_stage.entry(next_stage.args[0], next_stage.args[1], next_stage.args[2], next_stage.args[3],
                     next_stage.args[4]);

    panic("Next stage returned!\n");
}
```

The initialization sequence inside `m1n1_main`:

| Call | Purpose |
|------|---------|
| `firmware_init()` | Parse firmware version from ADT; determines which hardware quirks apply |
| `heapblock_init()` | Set up the bump allocator used for loading payloads (lives just past m1n1's BSS/stack) |
| `gxf_init()` | Initialize the GXF (Guarded Execution Framework) used for EL3 management on some chips |
| `mcc_init()` | Initialize the Memory Caching Controller (carve-out management for secure regions) |
| `mmu_init()` | Enable the MMU with a flat identity mapping plus device-memory regions for MMIO |
| `aic_init()` | Initialize the Apple Interrupt Controller |
| `wdt_disable()` | Disable the Watchdog Timer that iBoot left armed (critical — without this, the system reboots after ~30 seconds) |
| `pmgr_init()` | Initialize the Power Manager; enables clocks for peripherals |
| `display_init()` + `fb_init()` | Bring up the Display Coprocessor (DCP) and framebuffer |
| `fb_display_logo()` | Show the m1n1 logo on-screen |
| `cpufreq_fixup()` | Apply any CPU frequency scaling fixups needed for the current SoC |
| `sep_init()` | Notify the Secure Enclave Processor so it doesn't time out |

After all hardware is up, `run_actions()` decides the boot path. Once `run_actions()` returns and `next_stage.entry` is set, m1n1 tears down everything it can (NVMe, USB, display, MMU) and jumps to the next stage with a tail-call. The `panic` after the call is a safety net: the next stage should never return.

## Stage 4: Choosing a Boot Path (src/main.c: run_actions)

`run_actions()` implements the decision tree for what m1n1 does after hardware is ready.

```bash
sed -n '71,139p' src/main.c
```

```output
void run_actions(void)
{
    bool usb_up = false;

#ifndef BRINGUP
#ifdef EARLY_PROXY_TIMEOUT
    int node = adt_path_offset(adt, "/chosen/asmb");
    u64 lp_sip0 = 0;

    if (node >= 0) {
        ADT_GETPROP(adt, node, "lp-sip0", &lp_sip0);
        printf("Boot policy: sip0 = %ld\n", lp_sip0);
    }

    if (!cur_boot_args.video.display && lp_sip0 == 127) {
        printf("Bringing up USB for early debug...\n");

        usb_init();
        usb_iodev_init();

        usb_up = true;

        printf("Waiting for proxy connection... ");
        for (int i = 0; i < EARLY_PROXY_TIMEOUT * 100; i++) {
            for (int j = 0; j < USB_IODEV_COUNT; j++) {
                iodev_id_t iodev = IODEV_USB0 + j;

                if (!(iodev_get_usage(iodev) & USAGE_UARTPROXY))
                    continue;

                usb_iodev_vuart_setup(iodev);
                iodev_handle_events(iodev);
                if (iodev_can_write(iodev) || iodev_can_write(IODEV_USB_VUART)) {
                    printf(" Connected!\n");
                    uartproxy_run(NULL);
                    return;
                }
            }

            mdelay(10);
            if (i % 100 == 99)
                printf(".");
        }
        printf(" Timed out\n");
    }
#endif
#endif

    printf("Checking for payloads...\n");

    if (payload_run() == 0) {
        printf("Valid payload found\n");
        return;
    }
    fb_set_active(true);

    printf("No valid payload found\n");

#ifndef BRINGUP
    if (!usb_up) {
        usb_init();
        usb_iodev_init();
    }
#endif

    printf("Running proxy...\n");

    uartproxy_run(NULL);
}
```

There are three possible paths through `run_actions`:

**Path A — Early proxy debug** (compile-time flag `EARLY_PROXY_TIMEOUT`): If the system is booting without a display (headless) and the ADT's `lp-sip0` field equals 127 (a specific iBoot debug policy), m1n1 brings up USB early and waits for a host connection before trying any payload. This lets developers debug very early boot failures.

**Path B — Payload boot**: `payload_run()` scans the memory region immediately after m1n1's own binary (at `_payload_start`) looking for a kernel, device tree, and initramfs. If all required pieces are found, it boots directly into the kernel and this function never returns.

**Path C — Proxy mode**: If no valid payload is found (or payload_run fails), m1n1 initializes USB and calls `uartproxy_run(NULL)`. This turns the machine into a remote-controlled device: a host computer running the Python proxyclient can send commands over USB to read/write memory, call functions, and ultimately boot a kernel interactively. This is the primary workflow for kernel developers.

## Stage 5: Payload Detection and Loading (src/payload.c)

When a payload is concatenated to the m1n1 binary, `payload_run()` scans it sequentially. Each chunk of data is identified by its magic bytes.

```bash
sed -n '25,35p' src/payload.c
```

```output
static const u8 gz_magic[] = {0x1f, 0x8b};
static const u8 xz_magic[] = {0xfd, '7', 'z', 'X', 'Z', 0x00};
static const u8 fdt_magic[] = {0xd0, 0x0d, 0xfe, 0xed};
static const u8 kernel_magic[] = {'A', 'R', 'M', 0x64};          // at 0x38
static const u8 cpio_magic[] = {'0', '7', '0', '7', '0'};        // '1' or '2' next
static const u8 img4_magic[] = {0x16, 0x04, 'I', 'M', 'G', '4'}; // IA5String 'IMG4'
static const u8 sig_magic[] = {'m', '1', 'n', '1', '_', 's', 'i', 'g'};
static const u8 initramfs_magic[] = {
    'm', '1', 'n', '1', '_', 'i', 'n',
    'i', 't', 'r', 'a', 'm', 'f', 's'}; // followed by size as little endian uint32_t
static const u8 empty[] = {0, 0, 0, 0};
```

```bash
sed -n '216,263p' src/payload.c
```

```output
static void *load_one_payload(void *start, size_t size)
{
    u8 *p = start;

    if (!start)
        return NULL;

    if (!memcmp(p, gz_magic, sizeof gz_magic)) {
        printf("Found a gzip compressed payload at %p\n", p);
        return decompress_gz(p, size);
    } else if (!memcmp(p, xz_magic, sizeof xz_magic)) {
        printf("Found an XZ compressed payload at %p\n", p);
        return decompress_xz(p, size);
    } else if (!memcmp(p, fdt_magic, sizeof fdt_magic)) {
        return load_fdt(p, size);
    } else if (!memcmp(p, cpio_magic, sizeof cpio_magic)) {
        printf("Found a cpio initramfs at %p\n", p);
        return load_cpio(p, size);
    } else if (!memcmp(p + 0x38, kernel_magic, sizeof kernel_magic)) {
        printf("Found a kernel at %p\n", p);
        return load_kernel(p, size);
    } else if (!memcmp(p, sig_magic, sizeof sig_magic)) {
        u32 size;
        memcpy(&size, p + 8, 4);

        printf("Found a m1n1 signature at %p, skipping 0x%x bytes\n", p, size);
        return p + size;
    } else if (!memcmp(p, initramfs_magic, sizeof(initramfs_magic))) {
        u32 size;
        memcpy(&size, p + sizeof(initramfs_magic), 4);
        printf("Found a m1n1 initramfs payload at %p, 0x%x bytes\n", p, size);
        p += sizeof(initramfs_magic) + 4;
        return load_cpio(p, size);
    } else if (!memcmp(p, custom_logo_magic, sizeof(custom_logo_magic))) {
        printf("Found a m1n1 custom logo payload at %p, skipping 0x%lx bytes\n", p,
               sizeof(custom_logo_magic) + CUSTOM_LOGO_SIZE);
        return p + sizeof(custom_logo_magic) + CUSTOM_LOGO_SIZE;
    } else if (check_var(&p)) {
        return p;
    } else if (!memcmp(p, empty, sizeof empty) ||
               !memcmp(p + 0x05, img4_magic, sizeof img4_magic)) { // SEPFW after m1n1
        printf("No more payloads at %p\n", p);
        return NULL;
    } else {
        printf("Unknown payload at %p (magic: %02x%02x%02x%02x)\n", p, p[0], p[1], p[2], p[3]);
        return NULL;
    }
}
```

`load_one_payload` is a straightforward magic-byte dispatch table. Starting at `_payload_start`, it is called in a loop, and each call returns a pointer to the next payload (the byte immediately after the current one). The loop ends when `NULL` is returned.

Recognized payload types:

| Magic | Type | Action |
|-------|------|--------|
| `\x1f\x8b` | gzip | Decompress into heapblock, then recursively call `load_one_payload` on the result |
| `\xfd7zXZ\x00` | xz/lzma | Same, using the bundled minilzlib |
| `\xd0\x0d\xfe\xed` | FDT (device tree blob) | Save pointer as `fdt` if compatible with current machine |
| `07070` | cpio archive | Pass to `kboot_set_initrd` for the kernel's initial ramdisk |
| `ARM` at offset 0x38 | ARM64 kernel | Save pointer as `kernel`, copy if misaligned (must be 2 MiB aligned) |
| `m1n1_sig` | m1n1 signature | Skip over it (used by stage2 signing) |
| `m1n1_initramfs` | sized initramfs | Like cpio but with an explicit size header |
| `m1n1_logo_256128` | custom logo | Skip; already consumed by `fb_init` |
| text var | key=value config | Parsed and applied: display settings, chainload specs, TSO flag, etc. |
| zeros / IMG4 | end of stream | Return NULL to stop the loop |

Note the kernel magic check is at offset `0x38` (56 bytes in), which is where the ARM64 Linux Image header stores its magic number, not at byte 0.

```bash
sed -n '291,358p' src/payload.c
```

```output
int payload_run(void)
{
    const char *target = adt_getprop(adt, 0, "target-type", NULL);
    if (target) {
        strcpy(expect_compatible, "apple,");
        char *p = expect_compatible + strlen(expect_compatible);
        while (*target && p != expect_compatible + sizeof(expect_compatible) - 1) {
            *p++ = tolower(*target++);
        }
        *p = 0;
        printf("Devicetree compatible value: %s\n", expect_compatible);
    } else {
        printf("Cannot find target type! %p %p\n", target, adt);
        return -1;
    }

    void *p = _payload_start;

    while (p)
        p = load_one_payload(p, 0);

    if (chainload_spec) {
        return chainload_load(chainload_spec, chosen, chosen_cnt);
    }

    if (kernel && fdt) {
        cpufreq_init();
        smp_start_secondaries();
        mitigations_perform();
        if (enable_tso) {

            do_enable_tso();
            for (int i = 0; i < MAX_CPUS; i++) {
                if (i == boot_cpu_idx)
                    continue;
                if (smp_is_alive(i)) {
                    smp_call0(i, do_enable_tso);
                    smp_wait(i);
                }
            }
            kboot_set_chosen("apple,tso", "");
        }

        for (size_t i = 0; i < chosen_cnt; i++) {
            char *val = memchr(chosen[i], '=', MAX_VAR_NAME + 1);
            char var[MAX_VAR_NAME + 1];

            assert(val);
            memcpy(var, chosen[i], val - chosen[i]);
            var[val - chosen[i]] = 0; // Terminate var name
            if (kboot_set_chosen(var + 7, val + 1) < 0)
                printf("Failed to kboot set %s='%s'\n", chosen[i], val);
        }

        if (kboot_prepare_dt(fdt)) {
            printf("Failed to prepare FDT!\n");
            return -1;
        }

        return kboot_boot(kernel);
    } else if (kernel && !fdt) {
        printf("ERROR: Kernel found but no devicetree for %s available.\n", expect_compatible);
    } else if (!kernel && fdt) {
        printf("ERROR: Devicetree found but no kernel.\n");
    }

    return -1;
}
```

After scanning all payloads, `payload_run` checks what was found:

- The device tree `compatible` string is built from the ADT's `target-type` property (e.g. `J274` → `apple,j274`). Only a device tree that claims compatibility with this exact string will be accepted.
- If both `kernel` and `fdt` are set, the real boot sequence begins:
  1. **`cpufreq_init()`** — apply CPU frequency tables
  2. **`smp_start_secondaries()`** — wake all other CPU cores and bring them to a known state
  3. **Mitigations** — CPU security mitigations (Spectre variants etc.)
  4. **TSO mode** — optionally enable Total Store Ordering (a memory model relaxation that some code requires) on all cores
  5. **Chosen variables** — any `chosen.X=Y` config variables from the payload stream are injected into the FDT's `/chosen` node
  6. **`kboot_prepare_dt(fdt)`** — augment the FDT with all the hardware information Linux needs: memory maps, CPU topology, UART info, etc.
  7. **`kboot_boot(kernel)`** — jump to the kernel

- Alternatively, if a `chainload=` variable was seen, `chainload_load` loads another m1n1 binary from NVMe and jumps to it (used in the two-stage Asahi Linux installer setup).

## Stage 6: Proxy Mode (src/uartproxy.c)

When no payload is found, m1n1 enters proxy mode. This is the interactive developer interface: a host machine connects via USB (appearing as a CDC-ACM serial device) and sends binary commands to control the target device.

```bash
sed -n '13,75p' src/uartproxy.c
```

```output

typedef struct {
    u32 _pad;
    u32 type;
    union {
        ProxyRequest prequest;
        struct {
            u64 addr;
            u64 size;
            u32 dchecksum;
        } mrequest;
        u64 features;
    };
    u32 checksum;
} UartRequest;

#define REPLY_SIZE 36

typedef struct {
    u32 type;
    s32 status;
    union {
        ProxyReply preply;
        struct {
            u32 dchecksum;
        } mreply;
        struct uartproxy_msg_start start;
        u64 features;
    };
    u32 checksum;
    u32 _dummy; // Not transferred
} UartReply;

typedef struct {
    u32 type;
    u16 len;
    u16 event_type;
} UartEventHdr;

static_assert(sizeof(UartReply) == (REPLY_SIZE + 4), "Invalid UartReply size");

#define REQ_NOP      0x00AA55FF
#define REQ_PROXY    0x01AA55FF
#define REQ_MEMREAD  0x02AA55FF
#define REQ_MEMWRITE 0x03AA55FF
#define REQ_BOOT     0x04AA55FF
#define REQ_EVENT    0x05AA55FF

#define ST_OK      0
#define ST_BADCMD  -1
#define ST_INVAL   -2
#define ST_XFRERR  -3
#define ST_CSUMERR -4

#define PROXY_FEAT_DISABLE_DATA_CSUMS 0x01
#define PROXY_FEAT_ALL                (PROXY_FEAT_DISABLE_DATA_CSUMS)

static u32 iodev_proxy_buffer[IODEV_MAX];

#define CHECKSUM_INIT     0xDEADBEEF
#define CHECKSUM_FINAL    0xADDEDBAD
#define CHECKSUM_SENTINEL 0xD0DECADE
#define DATA_END_SENTINEL 0xB0CACC10
```

The proxy wire protocol is simple and self-synchronizing. Every request ends with the three-byte magic `0xAA 0x55 0xFF` (big-endian in the low 24 bits of the `type` word), which the receive loop scans for as a sync sequence so that a connection can be established or re-established at any time without resetting.

There are five top-level request types:

| Code | Name | Purpose |
|------|------|---------|
| `0x00AA55FF` | NOP | Handshake / negotiate optional features (currently: disable data checksums for faster USB transfers) |
| `0x01AA55FF` | PROXY | Execute a specific hardware operation (see proxy.h) |
| `0x02AA55FF` | MEMREAD | Read an arbitrary memory range to the host |
| `0x03AA55FF` | MEMWRITE | Write an arbitrary memory range from the host |
| `0x04AA55FF` | BOOT | Sent by m1n1 on startup to notify the host it's ready |
| `0x05AA55FF` | EVENT | Asynchronous notification from device to host (used by hypervisor) |

Every request includes a `checksum` of the header itself. MEMREAD/MEMWRITE additionally checksum the data payload. The checksum uses the memorable constants `0xDEADBEEF` (init) and `0xADDEDBAD` (final XOR).

```bash
sed -n '149,292p' src/uartproxy.c
```

```output
    while (running) {
        if (!start) {
            // Look for commands from any iodev on startup
            for (iodev = 0; iodev < IODEV_MAX;) {
                u8 b;
                if ((iodev_get_usage(iodev) & USAGE_UARTPROXY)) {
                    iodev_handle_events(iodev);
                    if (iodev_can_read(iodev) && iodev_read(iodev, &b, 1) == 1) {
                        iodev_proxy_buffer[iodev] >>= 8;
                        iodev_proxy_buffer[iodev] |= b << 24;
                        if ((iodev_proxy_buffer[iodev] & 0xffffff) == 0xAA55FF)
                            break;
                    }
                }
                iodev++;
                if (iodev == IODEV_MAX)
                    iodev = 0;
            }
        } else {
            // Stick to the current iodev for exceptions
            do {
                u8 b;
                iodev_handle_events(iodev);
                if (iodev_read(iodev, &b, 1) != 1) {
                    printf("Proxy: iodev read failed, exiting.\n");
                    return -1;
                }
                iodev_proxy_buffer[iodev] >>= 8;
                iodev_proxy_buffer[iodev] |= b << 24;
            } while ((iodev_proxy_buffer[iodev] & 0xffffff) != 0xAA55FF);
        }

        memset(&request, 0, sizeof(request));
        request.type = iodev_proxy_buffer[iodev];
        bytes = iodev_read(iodev, (&request.type) + 1, REQ_SIZE - 4);
        if (bytes != REQ_SIZE - 4)
            continue;

        if (checksum(&(request.type), REQ_SIZE - 4) != request.checksum) {
            memset(&reply, 0, sizeof(reply));
            reply.type = request.type;
            reply.status = ST_CSUMERR;
            reply.checksum = checksum(&reply, REPLY_SIZE - 4);
            iodev_write(iodev, &reply, REPLY_SIZE);
            continue;
        }

        memset(&reply, 0, sizeof(reply));
        reply.type = request.type;
        reply.status = ST_OK;

        uartproxy_iodev = iodev;

        switch (request.type) {
            case REQ_NOP:
                enabled_features = request.features & PROXY_FEAT_ALL;
                if (iodev == IODEV_UART) {
                    // Don't allow disabling checksums on UART
                    enabled_features &= ~PROXY_FEAT_DISABLE_DATA_CSUMS;
                }

                disable_data_csums = enabled_features & PROXY_FEAT_DISABLE_DATA_CSUMS;
                reply.features = enabled_features;
                break;
            case REQ_PROXY:
                ret = proxy_process(&request.prequest, &reply.preply);
                if (ret != 0)
                    running = 0;
                if (ret < 0)
                    printf("Proxy req error: %d\n", ret);
                break;
            case REQ_MEMREAD:
                if (request.mrequest.size == 0)
                    break;
                exc_count = 0;
                exc_guard = GUARD_RETURN;
                checksum_val = data_checksum((void *)request.mrequest.addr, request.mrequest.size);
                exc_guard = GUARD_OFF;
                if (exc_count)
                    reply.status = ST_XFRERR;
                reply.mreply.dchecksum = checksum_val;
                break;
            case REQ_MEMWRITE:
                exc_count = 0;
                exc_guard = GUARD_SKIP;
                if (request.mrequest.size != 0) {
                    // Probe for exception guard
                    // We can't do the whole buffer easily, because we'd drop UART data
                    write8(request.mrequest.addr, 0);
                    write8(request.mrequest.addr + request.mrequest.size - 1, 0);
                }
                exc_guard = GUARD_OFF;
                if (exc_count) {
                    reply.status = ST_XFRERR;
                    break;
                }
                bytes = iodev_read(iodev, (void *)request.mrequest.addr, request.mrequest.size);
                if (bytes != request.mrequest.size) {
                    reply.status = ST_XFRERR;
                    break;
                }
                checksum_val = data_checksum((void *)request.mrequest.addr, request.mrequest.size);
                reply.mreply.dchecksum = checksum_val;
                if (reply.mreply.dchecksum != request.mrequest.dchecksum) {
                    reply.status = ST_XFRERR;
                    break;
                }
                if (disable_data_csums) {
                    // Check the sentinel that should be present after the data
                    u32 sentinel = 0;
                    bytes = iodev_read(iodev, &sentinel, sizeof(sentinel));
                    if (bytes != sizeof(sentinel) || sentinel != DATA_END_SENTINEL) {
                        reply.status = ST_XFRERR;
                        break;
                    }
                }
                break;
            default:
                reply.status = ST_BADCMD;
                break;
        }
        sysop("dsb sy");
        sysop("isb");
        reply.checksum = checksum(&reply, REPLY_SIZE - 4);
        iodev_lock(uartproxy_iodev);
        iodev_queue(iodev, &reply, REPLY_SIZE);

        if ((request.type == REQ_MEMREAD) && (reply.status == ST_OK)) {
            iodev_queue(iodev, (void *)request.mrequest.addr, request.mrequest.size);

            if (disable_data_csums) {
                // Since there is no checksum, put a sentinel after the data so the receiver
                // can check that no packets were lost.
                u32 sentinel = DATA_END_SENTINEL;

                iodev_queue(iodev, &sentinel, sizeof(sentinel));
            }
        }

        iodev_unlock(uartproxy_iodev);
        // Flush all queued data
        iodev_write(iodev, NULL, 0);
        iodev_flush(iodev);
    }
```

The main loop of `uartproxy_run`:

1. **Sync scan** — Each byte is pushed into a 32-bit shift register. When the low 24 bits equal `0xAA55FF`, the full 4-byte type word (including the high 8 bits that identify the request kind) is considered received. This lets the host reconnect after a disconnect without any out-of-band reset signal.
2. **Read the rest of the request** — 60 more bytes complete the 64-byte request structure.
3. **Checksum verification** — The header checksum is verified; a mismatch returns `ST_CSUMERR` without processing.
4. **Dispatch**:
   - **REQ_MEMREAD**: Before reading, the exception guard is armed (`GUARD_RETURN`). If accessing the address triggers an exception, the guard catches it and sets `exc_count`. The guard prevents the whole proxy from crashing when the host asks to read an invalid address.
   - **REQ_MEMWRITE**: Similar guard, but using `GUARD_SKIP` which just counts the fault. The data is read directly from the iodev into the target address.
   - **REQ_PROXY**: Delegated to `proxy_process()` which handles the 100+ hardware operation codes.
5. **Reply** — After a `dsb sy` + `isb` (memory barrier) the reply is queued and flushed. For MEMREAD the raw memory data follows immediately after the reply header.

The exception guard mechanism (`exc_guard` and `exc_count`) is critical for safety: it allows the proxy to gracefully handle faults when exploring unknown hardware registers, turning hardware exceptions into error codes rather than panics.

## Stage 7: The Proxy Operation Set (src/proxy.h)

`proxy_process()` (implemented in `src/proxy.c`) handles the full set of operations that the host can request. These are grouped by function.

```bash
grep -E 'P_[A-Z_]+ = 0x|P_[A-Z_]+,' src/proxy.h | head -60
```

```output
    P_NOP = 0x000, // System functions
    P_EXIT,
    P_CALL,
    P_GET_BOOTARGS,
    P_GET_BASE,
    P_SET_BAUD,
    P_UDELAY,
    P_SET_EXC_GUARD,
    P_GET_EXC_COUNT,
    P_VECTOR,
    P_GET_SIMD_STATE,
    P_PUT_SIMD_STATE,
    P_REBOOT,
    P_SLEEP,
    P_GET_CHIPID,
    P_IC_IALLUIS = 0x300, // Cache and memory ops
    P_IC_IALLU,
    P_IC_IVAU,
    P_DC_IVAC,
    P_DC_ISW,
    P_DC_CSW,
    P_DC_CISW,
    P_DC_ZVA,
    P_DC_CVAC,
    P_DC_CVAU,
    P_DC_CIVAC,
    P_MMU_SHUTDOWN,
    P_MMU_INIT,
    P_MMU_DISABLE,
    P_MMU_RESTORE,
    P_MMU_INIT_SECONDARY,
    P_XZDEC = 0x400, // Decompression and data processing ops
    P_GZDEC,
    P_SMP_START_SECONDARIES = 0x500, // SMP and system management ops
    P_SMP_CALL,
    P_SMP_CALL_SYNC,
    P_SMP_WAIT,
    P_SMP_SET_WFE_MODE,
    P_SMP_IS_ALIVE,
    P_SMP_STOP_SECONDARIES,
    P_HEAPBLOCK_ALLOC = 0x600, // Heap and memory management ops
    P_MALLOC,
    P_MEMALIGN,
    P_FREE,
    P_KBOOT_BOOT = 0x700, // Kernel boot ops
    P_KBOOT_SET_CHOSEN,
    P_KBOOT_SET_INITRD,
    P_KBOOT_PREPARE_DT,
    P_PMGR_POWER_ENABLE = 0x800, // power/clock management ops
    P_PMGR_POWER_DISABLE,
    P_PMGR_ADT_POWER_ENABLE,
    P_PMGR_ADT_POWER_DISABLE,
    P_PMGR_RESET,
    P_IODEV_SET_USAGE = 0x900,
    P_IODEV_CAN_READ,
    P_IODEV_CAN_WRITE,
    P_IODEV_READ,
    P_IODEV_WRITE,
    P_IODEV_WHOAMI,
    P_USB_IODEV_VUART_SETUP,
```

```bash
grep -E 'P_[A-Z_]+ = 0x|P_[A-Z_]+,' src/proxy.h | tail -30
```

```output
    P_HV_PIN_CPU,
    P_HV_WRITE_HCR,
    P_HV_MAP_VIRTIO,
    P_VIRTIO_PUT_BUFFER,
    P_HV_EXIT_CPU,
    P_HV_ADD_TIME,
    P_FB_INIT = 0xd00,
    P_FB_SHUTDOWN,
    P_FB_BLIT,
    P_FB_UNBLIT,
    P_FB_FILL,
    P_FB_CLEAR,
    P_FB_DISPLAY_LOGO,
    P_FB_RESTORE_LOGO,
    P_FB_IMPROVE_LOGO,
    P_PCIE_INIT = 0xe00,
    P_PCIE_SHUTDOWN,
    P_NVME_INIT = 0xf00,
    P_NVME_SHUTDOWN,
    P_NVME_READ,
    P_NVME_FLUSH,
    P_MCC_GET_CARVEOUTS = 0x1000,
    P_DISPLAY_INIT = 0x1100,
    P_DISPLAY_CONFIGURE,
    P_DISPLAY_SHUTDOWN,
    P_DISPLAY_START_DCP,
    P_DISPLAY_IS_EXTERNAL,
    P_DAPF_INIT_ALL = 0x1200,
    P_DAPF_INIT,
    P_CPUFREQ_INIT = 0x1300,
```

The operation codes are grouped into numeric ranges, making it easy to identify the category of any given request:

| Range | Category | Example operations |
|-------|----------|-------------------|
| `0x000` | System | `P_CALL` (call any function), `P_REBOOT`, `P_GET_BOOTARGS`, `P_SET_EXC_GUARD` |
| `0x100` | Register I/O | `P_READ64`/`P_WRITE64` (and 32/16/8 variants), `P_SET`/`P_CLEAR`/`P_MASK` |
| `0x200` | Memory blocks | `P_MEMCPY`, `P_MEMSET` |
| `0x300` | Cache/MMU | All `IC_`/`DC_` cache ops, `P_MMU_INIT`/`SHUTDOWN` |
| `0x400` | Decompression | `P_XZDEC`, `P_GZDEC` (decompress in place on device) |
| `0x500` | SMP | Start/stop secondary CPUs, call functions on specific CPUs |
| `0x600` | Memory mgmt | `P_MALLOC`, `P_HEAPBLOCK_ALLOC` |
| `0x700` | Kernel boot | `P_KBOOT_BOOT`, `P_KBOOT_PREPARE_DT`, `P_KBOOT_SET_INITRD` |
| `0x800` | Power mgmt | `P_PMGR_POWER_ENABLE`/`DISABLE`, `P_PMGR_RESET` |
| `0x900` | I/O devices | `P_IODEV_READ`/`WRITE`, `P_USB_IODEV_VUART_SETUP` |
| `0xa00` | Tunables | Apply Apple-specific system tuning tables |
| `0xb00` | DART (IOMMU) | Map/unmap IOMMU translations |
| `0xc00` | Hypervisor | `P_HV_INIT`, `P_HV_MAP`, `P_HV_START`, VirtIO |
| `0xd00` | Framebuffer | `P_FB_BLIT`, `P_FB_FILL`, `P_FB_DISPLAY_LOGO` |
| `0xe00` | PCIe | `P_PCIE_INIT`/`SHUTDOWN` |
| `0xf00` | NVMe | `P_NVME_READ`/`FLUSH` |
| `0x1000`+ | Advanced | MCC carveouts, Display/DCP, CPU frequency scaling |

The `P_CALL` operation at `0x002` deserves special mention: it takes an arbitrary function pointer and up to 6 arguments and calls it directly. Combined with `P_WRITE64` to load code and `P_MEMWRITE` to upload data, this gives the host total control over the device — it is effectively a remote code execution interface by design.

## The Apple Device Tree (src/adt.c, src/adt.h)

Throughout all of the above, the Apple Device Tree (ADT) is the primary source of hardware configuration information. It is Apple's proprietary variant of the Open Firmware device tree format.

```bash
grep -n 'adt_path_offset\|adt_getprop\|ADT_GETPROP\|ADT_FOREACH' src/startup.c src/main.c | head -20
```

```output
src/startup.c:88:    int node = adt_path_offset(adt, "/chosen");
src/startup.c:97:    const char *p = adt_getprop(adt, node, "firmware-version", &len);
src/startup.c:138:            int anode = adt_path_offset(adt, "/arm-io/mcc");
src/startup.c:149:            if (anode > 0 && ADT_GETPROP(adt, anode, "dcs_num_channels", &dcs_num_channels) > 0)
src/startup.c:174:    int node = adt_path_offset(adt, "/cpus");
src/startup.c:176:        ADT_FOREACH_CHILD(adt, node)
src/startup.c:178:            const char *state = adt_getprop(adt, node, "state", NULL);
src/startup.c:182:                if (ADT_GETPROP(adt, node, "cpu-id", &cpu_id) == sizeof(cpu_id))
src/main.c:42:    const char *model = (const char *)adt_getprop(adt, 0, "model", NULL);
src/main.c:43:    const char *target = (const char *)adt_getprop(adt, 0, "target-type", NULL);
src/main.c:55:    int chosen = adt_path_offset(adt, "/chosen");
src/main.c:57:        if (ADT_GETPROP(adt, chosen, "board-id", &board_id) < 0)
src/main.c:59:        if (ADT_GETPROP(adt, chosen, "chip-id", &chip_id) < 0)
src/main.c:77:    int node = adt_path_offset(adt, "/chosen/asmb");
src/main.c:81:        ADT_GETPROP(adt, node, "lp-sip0", &lp_sip0);
```

The ADT is used pervasively. A few representative examples from just the startup and main files:

- `/chosen` → board-id, chip-id, firmware-version, lp-sip0 (boot policy)
- `/cpus` → enumerate CPUs, find which one is running
- `/arm-io/mcc` → memory controller channel count (for computing actual RAM size)
- Root node → `model` (e.g. "MacBook Pro (14-inch, M1 Pro, 2021)"), `target-type` (e.g. "J314s")

The ADT API mirrors the Linux kernel's libfdt API: `adt_path_offset` resolves a path like `/arm-io/uart0` to an integer node handle, and `adt_getprop`/`ADT_GETPROP` retrieve typed properties by name. `ADT_FOREACH_CHILD` iterates over child nodes.

The global `adt` pointer (set in `_start_c` using the physical-address translation trick) is accessible from everywhere in the codebase without being passed as an argument.

## The Hypervisor (src/hv.c, src/hv_vm.c, src/hv_exc.c)

One of m1n1's most powerful features beyond booting Linux is its built-in hypervisor. It allows the host to run a guest OS (typically macOS or another Linux) inside a virtual machine and inspect every MMIO access, every exception, every interrupt.

```bash
grep 'P_HV' src/proxy.h
```

```output
    P_HV_INIT = 0xc00,
    P_HV_MAP,
    P_HV_START,
    P_HV_TRANSLATE,
    P_HV_PT_WALK,
    P_HV_MAP_VUART,
    P_HV_TRACE_IRQ,
    P_HV_WDT_START,
    P_HV_START_SECONDARY,
    P_HV_SWITCH_CPU,
    P_HV_SET_TIME_STEALING,
    P_HV_PIN_CPU,
    P_HV_WRITE_HCR,
    P_HV_MAP_VIRTIO,
    P_HV_EXIT_CPU,
    P_HV_ADD_TIME,
```

The hypervisor is activated from the host side using the HV proxy operations:

1. `P_HV_INIT` — Set up the stage-2 page tables and EL2 control registers
2. `P_HV_MAP` — Map guest physical address ranges (passthrough or trapped MMIO)
3. `P_HV_MAP_VUART` — Install a virtual UART so the guest's serial output appears on the host
4. `P_HV_TRACE_IRQ` — Enable interrupt tracing for a specific interrupt line
5. `P_HV_START` — Jump into the guest OS (does not return until guest exits)
6. `P_HV_START_SECONDARY` / `P_HV_EXIT_CPU` — Manage virtual SMP CPUs

When the guest triggers an exception (MMIO access to a trapped region, synchronous abort, IRQ), control returns to m1n1's EL2 exception handler in `src/hv_exc.c`. The handler packages the event into a `REQ_EVENT` message and sends it to the host via `uartproxy_send_event`. The host's Python scripts then decide how to handle it (emulate a device, inject an interrupt, or just log and continue).

This architecture made m1n1 an invaluable reverse-engineering tool: by running macOS inside the hypervisor, the Asahi Linux team could observe exactly which MMIO registers macOS accesses to initialize each piece of hardware, then replicate that behavior in Linux drivers.

## The Python Proxyclient (proxyclient/)

On the host side, the proxyclient Python package is the counterpart to the firmware's proxy loop. It implements the same wire protocol and exposes a high-level API for interacting with the device.

```bash
ls proxyclient/m1n1/*.py | head -20
```

```output
proxyclient/m1n1/__init__.py
proxyclient/m1n1/adt.py
proxyclient/m1n1/asm.py
proxyclient/m1n1/constructutils.py
proxyclient/m1n1/find_regs.py
proxyclient/m1n1/gpiola.py
proxyclient/m1n1/hostutils.py
proxyclient/m1n1/ishell.py
proxyclient/m1n1/ishell_ext.py
proxyclient/m1n1/loadobjs.py
proxyclient/m1n1/macho.py
proxyclient/m1n1/malloc.py
proxyclient/m1n1/proxy.py
proxyclient/m1n1/proxyutils.py
proxyclient/m1n1/setup.py
proxyclient/m1n1/shell.py
proxyclient/m1n1/sysreg.py
proxyclient/m1n1/tgtypes.py
proxyclient/m1n1/toolchain.py
proxyclient/m1n1/utils.py
```

```bash
ls proxyclient/m1n1/hw/ | head -20
```

```output
admac.py
aes.py
agx.py
ane.py
asc.py
atc.py
codecs
dart.py
dart8020.py
dart8110.py
dockchannel.py
dwc3.py
i2c.py
isp.py
jpeg.py
mca.py
nco.py
pmgr.py
pmu.py
prores.py
```

The proxyclient package structure:

- **proxy.py** — Low-level wire protocol; wraps each `P_*` operation in a Python method. `p.read64(addr)` sends a `P_READ64` request and returns the value.
- **proxyutils.py** — Higher-level utilities built on proxy.py: memory search, struct reading, MMIO region helpers.
- **adt.py** — Apple Device Tree parser; reads the ADT from the device and presents it as a Python object tree. Used to discover hardware base addresses without hardcoding them.
- **macho.py** — Mach-O parser for loading m1n1 itself or other payloads.
- **loadobjs.py** — Dynamic code loading: compile a C file and upload it to the device, then call functions in it via `P_CALL`. This is used extensively for rapid hardware bring-up.
- **sysreg.py** — Definitions of all ARM64 system registers with human-readable field names.
- **hw/*.py** — Hardware-specific Python modules (one per IP block): `dart.py` for the DART IOMMU, `pmgr.py` for the power manager, `agx.py` for the GPU, `dcp/` for the display coprocessor, etc. Each module knows the register layout and provides methods like `dart.iomap()` or `pmgr.enable('uart0')`.
- **ishell.py** — An IPython-based interactive shell that connects to the device and drops the user into a Python REPL with `p` (proxy), `u` (proxyutils), and `adt` pre-imported.

A typical developer session: `python3 proxyclient/tools/shell.py /dev/ttyACM0` opens the shell, then `p.read32(0x23b040000)` reads a UART register, or `adt['/arm-io/uart0']['reg'][0]` looks up the UART base address from the device tree.

## The Rust Components (rust/)

m1n1 also contains Rust code, linked into the final binary as `librust.a`. The Rust components handle tasks where safety and correctness are especially important.

```bash
ls rust/src/*.rs
```

```output
rust/src/adt.rs
rust/src/chainload.rs
rust/src/dlmalloc.rs
rust/src/float.rs
rust/src/gpt.rs
rust/src/lib.rs
rust/src/nvme.rs
rust/src/print.rs
```

The Rust components in `rust/src/`:

- **adt.rs** — A Rust reimplementation of the ADT parser with safe, iterator-based access. Used by the Rust NVMe and GPT code to find device register addresses without going through C.
- **nvme.rs** — NVMe controller driver. Handles PCIe-attached NVMe SSDs for reading the Asahi Linux partition during chainloading.
- **gpt.rs** — GUID Partition Table parser. Locates the Asahi Linux partitions on the NVMe device by GUID.
- **chainload.rs** — Implements the two-stage chainloading: reads the stage-2 m1n1 binary from NVMe, copies it into memory, and vectors to it.
- **dlmalloc.rs** — Rust bindings to the C dlmalloc allocator (so Rust code can use the same heap).
- **float.rs** — Floating-point support stubs.

The Rust code is compiled with `no_std` (no standard library) and linked against the C runtime. `lib.rs` exports C-compatible `#[no_mangle]` functions that the C code calls like any other function.

## The Build System (Makefile)

The Makefile ties everything together. Here are the key structural decisions.

```bash
grep -E '^(CC|LD|ARCH|RUSTC|TARGETS|all:|m1n1\.|BUILD_OBJS|OBJS|RUST_LIBS)' Makefile | head -30
```

```output
ARCH ?=
ARCH ?= aarch64-linux-gnu-
CC := $(TOOLCHAIN)clang --target=$(ARCH)
LD := $(LLDDIR)ld.lld
CC := $(TOOLCHAIN)$(ARCH)gcc
LD := $(TOOLCHAIN)$(ARCH)ld
LDFLAGS := -EL -maarch64elf --no-undefined -X -Bsymbolic \
BUILD_OBJS := $(patsubst %,build/%,$(OBJECTS))
all: build/$(TARGET) build/$(TARGET_RAW)
```

```bash
grep -E '^(TARGET |OBJECTS |RUST_LIBS|build/librust)' Makefile | head -20
```

```output
OBJECTS := \
TARGET := m1n1.macho
```

```bash
grep -A3 'build/librust\|cargo build\|TARGET_RAW' Makefile | head -20
```

```output
TARGET_RAW := m1n1.bin

DEPDIR := build/.deps

--
all: build/$(TARGET) build/$(TARGET_RAW)
clean:
	rm -rf build/* build/.deps
format:
--
	$(QUIET)cargo build $(CARGO_FLAGS) --target $(RUSTARCH) --lib --release --manifest-path rust/Cargo.toml --target-dir build
	$(QUIET)cp "build/$(RUSTARCH)/release/${RUST_LIB}" "$@"

build/%.o: src/%.S
```

The build produces two output formats:

- **`build/m1n1.macho`** — A Mach-O binary for macOS ≤12.0's `kmutil configure-boot` tool
- **`build/m1n1.bin`** — A raw flat binary for macOS ≥12.1 with `--raw --entry-point 2048`

Both are compiled with Clang (preferred) or GCC in cross-compilation mode targeting `aarch64-linux-gnu`. The Rust library is built with `cargo build --release --target aarch64-unknown-none` (bare-metal, no OS) and the resulting `.a` is linked alongside the C objects.

The two linker scripts (`m1n1.ld` for Mach-O, `m1n1-raw.ld` for the flat binary) share the same C/Rust objects but produce different binary layouts — the Mach-O version includes all the Mach-O header structures inline (as constant data emitted by the linker script itself), while the raw version strips these.

## Putting It All Together: The Full Boot Flow

Here is the complete path from power-on to Linux kernel, condensed:

```bash
cat <<'EOF'
Boot flow summary:

1. Apple ROM → iBoot (Apple's closed-source firmware)
2. iBoot loads m1n1.macho/m1n1.bin from the OS volume
3. iBoot calls _start (src/start.S) with boot_args pointer in x0
4. Assembly: print m1n1rn, set up stack, apply relocations, drop to EL1
5. _start_c (src/startup.c): zero BSS, parse boot_args, find ADT, init UART, init CPU
6. m1n1_main (src/main.c): firmware_init → mmu_init → aic_init → wdt_disable →
                            pmgr_init → display_init → sep_init
7. run_actions (src/main.c):
   A. payload_run (src/payload.c): scan _payload_start for kernel+dtb+initrd
      → kboot_prepare_dt → kboot_boot → Linux kernel entry
   B. No payload: uartproxy_run → wait for host proxy commands
      → host calls P_KBOOT_BOOT → Linux kernel entry
8. m1n1 tears down USB/display/MMU and vectors to kernel
9. Linux boots

EOF
```

```output
Boot flow summary:

1. Apple ROM → iBoot (Apple's closed-source firmware)
2. iBoot loads m1n1.macho/m1n1.bin from the OS volume
3. iBoot calls _start (src/start.S) with boot_args pointer in x0
4. Assembly: print m1n1rn, set up stack, apply relocations, drop to EL1
5. _start_c (src/startup.c): zero BSS, parse boot_args, find ADT, init UART, init CPU
6. m1n1_main (src/main.c): firmware_init → mmu_init → aic_init → wdt_disable →
                            pmgr_init → display_init → sep_init
7. run_actions (src/main.c):
   A. payload_run (src/payload.c): scan _payload_start for kernel+dtb+initrd
      → kboot_prepare_dt → kboot_boot → Linux kernel entry
   B. No payload: uartproxy_run → wait for host proxy commands
      → host calls P_KBOOT_BOOT → Linux kernel entry
8. m1n1 tears down USB/display/MMU and vectors to kernel
9. Linux boots

```

The key architectural insight of m1n1 is the separation between the **payload path** (for production use — just concatenate files and boot) and the **proxy path** (for development — interactive host control with full hardware access). Both paths converge at `kboot_boot(kernel)`, which sets `next_stage.entry` and returns to `m1n1_main` for the final teardown and jump.

The codebase is small by embedded standards (roughly 25,000 lines of C plus Rust and Python), but it handles an impressive range of complexity: position-independent loading, multi-exception-level ARM64 code, a full hypervisor, USB device drivers, NVMe storage, Apple-proprietary power management, and a remote debugging protocol — all in a binary that iBoot can load in under a second.
