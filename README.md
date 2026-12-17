# Portos

Portos is a lightweight real-time operating system written in C for embedded processors. Its unit of work is a **priority function**. You call it with ordinary C arguments, and the scheduler decides whether to run it immediately or save the call for later.

Priority functions share a stack, so each service can have its own priority without needing its own task, stack and mailbox. Each call runs to completion, but higher-priority work can preempt it.

## When does a call run?

`work` runs at priority 3. Each call to `mark` sets its own priority through the `level` argument.

```c
#include <stdio.h>
#include <portos.h>

void mark(po_priority(level), int level, char tag)
{
    putchar(tag);
}

void work(po_priority(3))
{
    mark(po_priority, 2, 'A');
    mark(po_priority, 5, 'B');
    mark(po_priority, 3, 'C');
    putchar('D');
}

int main(void)
{
    po_init();
    work(po_priority);
    putchar('\n');
    return 0;
}
```

The program prints **`BDCA`**.

1. `A` has lower priority than `work`, so Portos queues it.
2. `B` has higher priority and runs immediately.
3. `C` has the same priority as `work`, so it waits. Execution continues in `work`, which prints `D`.
4. When `work` finishes, the scheduler runs `C` at priority 3 and then `A` at priority 2.

A driver can use this rule to serialize access to a peripheral. If all access goes through priority functions at the same level, their calls execute one at a time in arrival order.

<details>
<summary>Run the example on Linux with GCC</summary>

Save the example as `demo.c` in the repository root. These commands use the simulation target and the memory regions defined in [test/po_init.c](test/po_init.c).

```sh
(
    set -eu
    out=$(mktemp -d)
    gcc -std=gnu99 tools/po_preprocess.c -o "$out/po_preprocess"
    for src in demo.c test/po_init.c src/po_*.c; do
        stem="$out/$(basename "$src" .c)"
        gcc -E -Iinclude -Iinclude/target_sim "$src" -o "$stem.i"
        "$out/po_preprocess" "$stem.i" "$stem.c"
    done
    gcc -std=gnu99 "$out"/*.c -o "$out/demo"
    "$out/demo"
)
```

This example was tested with GCC 14.2 on x86-64 Linux. The original [logging code](src/po_log.c) stores a format-string pointer in an `int`. GCC warns about pointer truncation on 64-bit hosts. The example uses `putchar`, which bypasses Portos logging.

</details>

## How it works

The [Portos preprocessor](tools/po_preprocess.c) runs after the standard C preprocessor and before compilation. It generates a [wrapper](include/po_prep.h) for each priority function. The fast path calls the function directly. For a deferred call, the wrapper saves the argument values in a record that the scheduler can dispatch later.

Two details matter when a call can outlive its caller. Priority functions return `void`, and pointer arguments are copied by value. Any data they reference must remain valid until the function finishes.

The [scheduler](src/po_function.c) tracks pending priorities in a bitmap and keeps a FIFO queue at each priority. It finds the highest ready priority by locating the most significant set bit. The [scheduler test](test/po_func_test.c) exercises nested calls, priority order and simulated interrupts.

## Further reading

- [Portos User and Reference Guide](doc/portos_guide.docx) covers priority functions, timers, signals, queues and memory management.
- [Test suite](test/po_test.c) exercises the scheduler, allocator, hash tables, signals and queues.
- Target interfaces are provided for [ARM](include/target_arm), [TI DSP/BIOS](include/target_dspbios) and [host simulation](include/target_sim).

Portos v1.7.0 · Rabih Chrabieh · 2003–2014
