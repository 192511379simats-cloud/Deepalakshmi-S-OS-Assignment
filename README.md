# CSA04 – Operating Systems – Assignment 1 (CO1)

**Student:** Deepalakshmi S  
**Register number:** 192511379  
**Scenario:** Operating-system design for a smart metro rail network

## Environment used for the captured execution
- Linux: Debian GNU/Linux container, x86_64 (kernel `6.18.64`)
- Compiler: GCC 14.2.0
- Python: 3.13.5
- Build flags: `gcc -std=c11 -O2 -Wall -Wextra -pedantic`
- Note: `strace` is not installed in the supplied execution environment. No fabricated `strace` output is included. The report provides exact commands and explains how to capture it on a Linux host with strace installed.

## Build and run
```bash
gcc -std=c11 -O2 -Wall -Wextra -pedantic Task05/line_count.c -o Task05/line_count
./Task05/line_count

gcc -std=c11 -O2 -Wall -Wextra -pedantic Task06/process_status.c -o Task06/process_status
./Task06/process_status

gcc -std=c11 -O2 -Wall -Wextra -pedantic Task09/avg_access.c -o Task09/avg_access
./Task09/avg_access

gcc -std=c11 -O2 -Wall -Wextra -pedantic Task10/benchmark.c -o Task10/benchmark
./Task10/benchmark
python3 Task11/plan_check.py
```

## Expected key results
- Task 05: `lines 5, bytes 69, read() calls 3`
- Task 06: jobs A and B exit with status 0 and 7; job C is killed by signal 9.
- Task 09: 110.800 ns, 4.978 ns and 2.090 ns for cases A, B and C.
- Task 11: six device classes checked; configuration validation passes.

## Evidence integrity
Screenshots in `evidence/` are generated from the actual command output captured in this Linux environment. `strace` evidence is explicitly marked unavailable because the executable is absent. Benchmark timings are environment-specific and should be rerun on the student's own Linux machine before submission. This repository does not claim safety certification or production readiness.

## Repository structure

Task folders Task01–Task12 contain task-specific notes, source programs, or evidence. Run `./run_all.sh` to compile and execute the available demonstrations. The report is delivered separately as DOCX and PDF.

## Final report
The formatted report is included in `submission/` in both editable DOCX and PDF formats. The PDF contains 49 pages.
