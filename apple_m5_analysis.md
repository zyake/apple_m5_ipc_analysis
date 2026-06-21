# Apple M5 — Microarchitecture & Performance Analysis

**Subject:** Apple M5 (`hw.model = Mac17,3`, MacBook Air, fanless)
**OS:** macOS 26.4.1 (build 25E253), arm64
**Date:** 2026-06-21
**Basis:** Empirical characterization via PMU counters during sysbench and Geekbench 6
runs on this specific machine. This is a *measurement-derived* profile, **not** an
Apple datasheet — figures marked **[measured]** come from hardware counters / `sysctl`;
those marked **[inferred]** are reasoned from the measurements and carry uncertainty.

---

## 1. Executive characterization

- **10-core CPU: 4 "Super" performance (P) cores + 6 "Efficiency" (E) cores**, no SMT.
- **Very wide P-core**: empirically sustains **> 6 instructions/cycle** (peak 6.15 IPC
  measured), implying a retire width of ~8 — among the widest commodity cores.
- **Deep out-of-order engine**: long-latency integer divides overlap well (a
  divide-heavy loop was only ~22% back-end-bound).
- **IPC is highly workload-dependent**: measured single-core P-core IPC spans
  **1.05 → 6.15** (6×) across real workloads.
- **E-cores deliver ~73% of P-core IPC** in the same workload phase (1.89 vs 2.60),
  and are narrower (peak IPC ~2.9 vs ~6.1).
- **All-core throughput is power/thermal limited** on this fanless Air: all-core active
  clocks drop to **~2 GHz** vs **~4–4.6 GHz** single-thread **[inferred]**.
- **Toolchain lags the silicon**: `clang -mcpu=native` resolves to **`apple-m4`** (no M5
  model yet), so codegen is tuned for the previous core.

---

## 2. Hardware specification (measured via `sysctl`)

| Property | Value |
|---|---|
| Brand | Apple M5 |
| Model | `Mac17,3` (MacBook Air) |
| `hw.cpufamily` / subfamily | `492472296` / `2` |
| Total cores | 10 physical = 10 logical (**no SMT**) |
| Performance cores ("Super") | 4 |
| Efficiency cores | 6 |
| RAM | 32 GiB (unified) |
| Page size | 16 KiB |
| Cache line | 128 B |
| Timebase | 24 MHz |

### Cache hierarchy (per perflevel)

| | P-core ("Super") | E-core ("Efficiency") |
|---|---|---|
| L1 instruction | **192 KiB** | 128 KiB |
| L1 data | **128 KiB** | 64 KiB |
| L2 (shared) | **16 MiB / 4 cores** | 6 MiB / 6 cores |

> The 128 KiB L1d and 192 KiB L1i on the P-core are unusually large (enabled by the
> 16 KiB page size). A System-Level Cache (SLC) almost certainly exists but is **not
> exposed** via `sysctl` (`hw.l3cachesize` absent).

---

## 3. Methodology

There is no `perf stat` on macOS. Two PMU access paths were used:

1. **Instruments `xctrace` "CPU Counters" (no root)** — top-down "CPU Bottlenecks"
   breakdown: each cycle classified as *Useful (retiring)* / *Instruction-processing
   (back-end)* / *Instruction-delivery (front-end)* / *Discarded (mispredict)*, in
   units of per-10,000 of cycles.
2. **`kperf`/`kpc` fixed PMU counters (root)** — a custom harness reads the two fixed
   counters (active cycles + retired instructions) per core. Two tools:
   - `ipc_wrap` — aggregate instructions/cycles over a child process's lifetime.
   - `ipc_timeline` — samples every 0.5 s and reports per-interval IPC split by P/E core.

   Both **self-calibrate** which fixed counter is instructions (via a high-IPC probe
   loop; calibration IPC measured 4.2–4.4) and count **system-wide** (on an idle
   machine the busy cores dominate; verified by an "active-GHz" sanity figure).

Counter mapping confirmed: `fixed[0] = active cycles`, `fixed[1] = retired instructions`.

---

## 4. Clock / frequency behaviour (from active-cycle counters)

The fixed cycle counter counts only **active** (non-idle) cycles, so
`active-cycles/sec` of a fully-busy core ≈ its clock.

| Condition | Active-GHz observed | Interpretation |
|---|---|---|
| 1 thread, sysbench prime | **4.04** [measured] | P-core sustained ~4.0 GHz on that load |
| 1 thread, Geekbench compute subtests | ~4.0–4.6 [measured] | P-core single-thread clock band |
| All-core (Geekbench multi) | sum peaked **~19.9 GHz** across 10 cores [measured] | ⇒ avg **~2.0 GHz/core** under all-core load [inferred] |

**Key finding:** the ~10× gap between single-thread (~4 GHz on one core) and all-core
(~2 GHz × 10) active-clock indicates **aggressive all-core downclocking** — expected for
the **fanless MacBook Air** power/thermal envelope. Sustained multi-core performance is
clock-limited, not just core-count-limited. *(Inference from the active-cycle sum; not a
direct frequency read.)*

---

## 5. IPC characterization (all workloads)

All IPC values are **[measured]** via the `kpc` fixed counters.

| Workload | IPC | Notes |
|---|---|---|
| sysbench `cpu` — overhead loop only* | 2.38 | back-end/dependency bound |
| sysbench `cpu` — real prime loop (patched) | 2.46 | branch-misprediction bound |
| Geekbench 6 CPU — whole run aggregate | 2.14 | blended over all subtests + P&E cores |
| Geekbench 6 — single-core, **P-core avg** | **2.87** | range **1.05 – 6.15** |
| Geekbench 6 — single-core, **P-core peak** | **6.15** | compute/ILP-heavy subtest |
| Geekbench 6 — multi-core, P-core | 2.60 | |
| Geekbench 6 — multi-core, E-core | 1.89 | peak 2.94 |

\* The stock sysbench CPU loop is removed by dead-code elimination (its result is
unused); that figure reflects event-dispatch overhead, not arithmetic. See the separate
sysbench report for the full story.

**The single most important observation:** there is **no single "M5 IPC."** The same
P-core ranges from ~1.0 IPC (memory-latency-bound) to ~6.1 IPC (ILP-friendly compute)
depending entirely on the workload.

---

## 6. Microarchitecture analysis

### 6.1 Execution width & out-of-order depth
- **Retire width ≈ 8 [inferred]** from the measured **6.15 IPC** peak (a core must be at
  least ~7–8-wide to retire 6+ instructions/cycle sustained).
- **Strong ILP extraction [measured/inferred]**: a loop dominated by integer `udiv`
  (long-latency, low-throughput) was only **21.8%** back-end-bound in the top-down
  profile — the OoO engine overlaps independent divides across iterations rather than
  serializing on them.

### 6.2 Branch prediction
- On a **data-dependent, unpredictable** branch (`if (c % l == 0) break;`), **27.0%** of
  cycles were *Discarded* (mis-speculation) — a substantial, measurable misprediction
  penalty.
- On predictable code the front-end is rarely the limiter (instruction-delivery
  bottleneck was ~2–12% across workloads), indicating an effective predictor + fetch
  for well-behaved control flow.

### 6.3 P-core vs E-core
| | P ("Super") | E ("Efficiency") |
|---|---|---|
| Same-phase IPC (multi-core) | 2.60 | 1.89 (~73% of P) |
| Peak IPC observed | 6.15 | 2.94 |
| L1d / L1i | 128/192 KiB | 64/128 KiB |
| L2 cluster | 16 MiB / 4 | 6 MiB / 6 |
- E-cores are **markedly narrower** (peak IPC ~2.9 vs ~6.1) and lower-clocked; they
  contribute throughput-efficiently but pull down any all-core IPC average.

### 6.4 Memory subsystem (multi-core scaling)
- In the all-core phase, the **memory-bound** subtests showed **~17 GHz of aggregate
  core activity but only ~1.32 IPC**, while **compute-bound** subtests at slightly lower
  activity (~15.7 GHz) hit **~2.92 IPC**.
- This high-utilization / low-IPC signature is the classic **memory-bandwidth wall**:
  with 10 cores sharing unified memory, bandwidth-bound kernels stall regardless of the
  cores' width. A meaningful fraction of the lower multi-core aggregate IPC is bandwidth,
  not core capability.

---

## 7. Top-down bottleneck profiles (`xctrace`, per-10,000 of cycles)

| Workload | Useful (retire) | Back-end | Front-end | Discarded (mispredict) |
|---|---|---|---|---|
| sysbench overhead loop | 31.5% | **65.5%** | 2.1% | 0.9% |
| sysbench real prime loop | 39.1% | 21.8% | 12.1% | **27.0%** |

Two workloads at nearly identical IPC (~2.4) with **opposite** bottleneck profiles —
one back-end-bound (a dependency chain), one misprediction-bound. Illustrates why IPC
alone is insufficient to characterize the M5; the bottleneck breakdown is essential.

---

## 8. Toolchain & ISA observations

- **`clang -mcpu=native` → `-target-cpu apple-m4`.** The LLVM in this Xcode (16.x) has no
  M5 scheduling model, so it tunes for the M4 (closest known core). Effect is scheduling /
  unroll heuristics, not new opcodes; the M5 is newer than the toolchain.
- **Feature flags enabled for the Apple baseline:** `+lse +fullfp16 +fp16fml +dotprod
  +aes +sha2 +sha3 +crc`.
- **LSE atomics are mandatory baseline.** clang emits single-instruction atomics
  (`swp`/`ldadd`/`cas` were present in a real binary) and refuses to generate the legacy
  ARMv8.0 `ldxr`/`stxr` retry loops even with `-march=armv8-a+nolse` on this target.
- **Not emitted by clang:** Apple AMX and ARM SME matrix units (no public codegen path);
  no M5-specific instructions exist in this toolchain.

---

## 9. Thermal / power envelope (fanless MacBook Air)

- `hw.model = Mac17,3` is a passively cooled MacBook Air.
- The ~2 GHz all-core active-clock vs ~4 GHz single-thread strongly suggests **power- and
  thermal-bound all-core operation** [inferred]. Over the 320 s Geekbench run there was no
  obvious cliff in the active-GHz trace, but sustained all-core clocks were already far
  below single-core peak — i.e. the chip's all-core ceiling here is set by the chassis,
  not the cores.
- Implication: M5 *single-thread* results from this machine should generalize to other M5
  systems; *sustained multi-core* results are Air-specific and would be higher on an
  actively-cooled chassis.

---

## 10. Summary of measured M5 traits

| Trait | Finding |
|---|---|
| Topology | 4 P + 6 E, no SMT, 32 GiB unified |
| P-core L1 / L2 | 128 KiB L1d, 192 KiB L1i, 16 MiB L2 / 4 cores |
| P-core peak IPC | **6.15** (⇒ ~8-wide) |
| P-core single-thread clock | ~4.0–4.6 GHz |
| E-core peak IPC | 2.94 (~73% of P same-phase) |
| All-core active clock | ~2 GHz/core (power/thermal-limited) |
| Divide handling | overlapped (not back-end-bound) |
| Misprediction cost | up to ~27% of cycles on unpredictable branches |
| Multi-core limiter | memory bandwidth on bandwidth-bound kernels |
| Atomics | mandatory LSE |
| Toolchain target | tunes as `apple-m4` |

---

## 11. Caveats & what could not be determined

- **System-wide counting** includes a little OS/background activity; mitigated by an idle
  machine and verified via the active-GHz figure, but not perfectly isolated.
- **Active clocks are inferred** from the active-cycle counter, not read from a frequency
  register; absolute peak clock and the exact all-core curve are approximate.
- **Retire width (~8) is inferred** from peak IPC, not from documentation.
- **SLC size, memory bandwidth (GB/s), and exact core frequencies** were not directly
  measurable with these tools.
- **SIMD/NEON workloads under-report** in IPC terms (one vector instruction does many
  lanes), so Geekbench IPC understates true compute throughput.
- **`kperf`/`kpc` is a private API**; behavior may change across macOS versions.
- **Thermal results are chassis-specific** (fanless Air); a Pro/Max or actively-cooled M5
  would show different sustained multi-core behavior.
- The **M5 has no dedicated LLVM model** in this toolchain, so `-mcpu=native` codegen is
  not optimally scheduled for it.

---

## 12. Data sources

- `sysctl hw.* machdep.cpu.*` — topology, caches, memory.
- `xctrace record --template 'CPU Counters'` — top-down bottleneck breakdowns.
- `ipc_wrap` / `ipc_timeline` (`kperf`/`kpc` fixed counters) — IPC aggregate + timeline.
- Workloads: sysbench `cpu` (Homebrew 1.0.20 and source-built 1.1.0), Geekbench 6.7.1 CPU.
- Raw timeline: `/tmp/ipc/gb_timeline.txt` (635 samples over 320 s).

---

# Appendices

## Appendix A — Measurement tools (developed for this analysis)

### A.1 Why custom tools

macOS ships no `perf stat`. True IPC requires the CPU's hardware PMU. Two access paths
exist: Apple's Instruments/`xctrace` (top-down breakdown, no root) and the **private
`kperf`/`kpc` framework** (raw counter values, root required). The two tools below use
the latter to read the **FIXED** counters, of which every Apple core has exactly two:
**active cycles** and **retired instructions** — sufficient for IPC.

### A.2 Shared design

1. **Runtime symbol loading** — `kperf` has no public header, so the `kpc_*` functions
   are resolved with `dlopen`/`dlsym`.
2. **Counters used** — FIXED class only (`KPC_CLASS_FIXED_MASK`). Using configurable
   counters (cache misses, branch events, …) would require programming event selectors
   via the companion `kperfdata`/`kpep` API — far more code — and was out of scope.
3. **Privileged setup** — `kpc_force_all_ctrs_set(1)` then `kpc_set_counting(FIXED)`.
   These require root; that is the sole reason the tools need `sudo`.
4. **Self-calibration** — the fixed-counter index→meaning order is undocumented, so each
   run first executes a high-IPC probe (200M iterations of four independent `volatile`
   adds). The counter that grows *more* is "instructions". Observed: `inst_idx = 1`,
   calibration IPC ≈ 4.2–4.4 (a sane high-IPC value, confirming the labelling).
5. **System-wide counting** — `kpc_get_cpu_counters(all_cpus=true, …)` returns every
   core's counters. macOS offers no reliable thread pinning, so the tools read all cores
   and sum; on an idle machine the busy cores dominate. An "active-GHz" figure
   (`cycles/sec`) flags background contamination.

### A.3 `ipc_wrap` — aggregate IPC

Snapshot all-core counters → `fork`/`exec` the child (everything after `--`) →
`waitpid` → snapshot again → report summed deltas as instructions, cycles, IPC, and
active-GHz. One number per run.

```c
// ipc_wrap.c — system-wide retired-instructions / active-cycles (IPC) across a child run.
// Build: clang -O2 -o ipc_wrap ipc_wrap.c   Run: sudo ./ipc_wrap -- <cmd> [args]
#include <dlfcn.h>
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <unistd.h>
#include <stdbool.h>
#include <sys/wait.h>
#include <sys/sysctl.h>
#include <time.h>

#define KPC_CLASS_FIXED        (0)
#define KPC_CLASS_FIXED_MASK   (1u << KPC_CLASS_FIXED)
#define KPC_MAX_COUNTERS 32

typedef int      (*kpc_force_all_ctrs_set_t)(int val);
typedef int      (*kpc_set_counting_t)(uint32_t classes);
typedef uint32_t (*kpc_get_counter_count_t)(uint32_t classes);
typedef int      (*kpc_get_cpu_counters_t)(bool all_cpus, uint32_t classes, int *curcpu, uint64_t *buf);
static kpc_force_all_ctrs_set_t kpc_force_all_ctrs_set;
static kpc_set_counting_t       kpc_set_counting;
static kpc_get_counter_count_t  kpc_get_counter_count;
static kpc_get_cpu_counters_t   kpc_get_cpu_counters;

static int load_kperf(void) {
    void *h = dlopen("/System/Library/PrivateFrameworks/kperf.framework/kperf", RTLD_LAZY);
    if (!h) { fprintf(stderr, "dlopen kperf failed: %s\n", dlerror()); return -1; }
    kpc_force_all_ctrs_set = (kpc_force_all_ctrs_set_t)dlsym(h, "kpc_force_all_ctrs_set");
    kpc_set_counting       = (kpc_set_counting_t)dlsym(h, "kpc_set_counting");
    kpc_get_counter_count  = (kpc_get_counter_count_t)dlsym(h, "kpc_get_counter_count");
    kpc_get_cpu_counters   = (kpc_get_cpu_counters_t)dlsym(h, "kpc_get_cpu_counters");
    if (!kpc_force_all_ctrs_set || !kpc_set_counting || !kpc_get_counter_count || !kpc_get_cpu_counters) {
        fprintf(stderr, "dlsym failed\n"); return -1;
    }
    return 0;
}

static int g_ncpu = 0; static uint32_t g_fixed = 0;
static int snapshot(uint64_t *out) {            // sum fixed counters over all CPUs
    static uint64_t buf[KPC_MAX_COUNTERS * 64];
    int curcpu = 0;
    if (kpc_get_cpu_counters(true, KPC_CLASS_FIXED_MASK, &curcpu, buf)) return -1;
    for (uint32_t c = 0; c < g_fixed; c++) out[c] = 0;
    for (int cpu = 0; cpu < g_ncpu; cpu++)
        for (uint32_t c = 0; c < g_fixed; c++) out[c] += buf[cpu * g_fixed + c];
    return 0;
}
static uint64_t calib_work(void) {              // high-IPC probe to label counters
    volatile uint64_t a=1,b=2,c=3,d=4;
    for (uint64_t i=0;i<200000000ULL;i++){a+=1;b+=1;c+=1;d+=1;}
    return a+b+c+d;
}

int main(int argc, char **argv) {
    int ci = -1;
    for (int i=1;i<argc;i++) if (!strcmp(argv[i],"--")) { ci=i+1; break; }
    if (ci<0||ci>=argc){ fprintf(stderr,"usage: %s -- <command> [args]\n",argv[0]); return 2; }
    if (load_kperf()) return 1;
    size_t len=sizeof(g_ncpu);
    if (sysctlbyname("hw.logicalcpu",&g_ncpu,&len,NULL,0)||g_ncpu<=0){ fprintf(stderr,"no logicalcpu\n"); return 1; }
    if (kpc_force_all_ctrs_set(1)){ fprintf(stderr,"force_all_ctrs_set failed (root?)\n"); return 1; }
    g_fixed = kpc_get_counter_count(KPC_CLASS_FIXED_MASK);
    if (g_fixed<2){ fprintf(stderr,"unexpected fixed count %u\n",g_fixed); return 1; }
    if (kpc_set_counting(KPC_CLASS_FIXED_MASK)){ fprintf(stderr,"set_counting failed (root?)\n"); return 1; }
    printf("CPUs=%d  fixed-counters/CPU=%u\n", g_ncpu, g_fixed);

    uint64_t cs[KPC_MAX_COUNTERS]={0}, ce[KPC_MAX_COUNTERS]={0};
    snapshot(cs); volatile uint64_t sink=calib_work(); (void)sink; snapshot(ce);
    uint64_t d0=ce[0]-cs[0], d1=ce[1]-cs[1];
    int inst_idx=(d1>d0)?1:0, cyc_idx=inst_idx^1;
    printf("calibration: fixed[0]=%llu fixed[1]=%llu -> inst_idx=%d (calib IPC=%.2f)\n",
           (unsigned long long)d0,(unsigned long long)d1,inst_idx,
           (double)(inst_idx?d1:d0)/(double)(cyc_idx?d1:d0));

    uint64_t s[KPC_MAX_COUNTERS]={0}, e[KPC_MAX_COUNTERS]={0}; struct timespec t0,t1;
    snapshot(s); clock_gettime(CLOCK_MONOTONIC,&t0);
    pid_t pid=fork();
    if (pid==0){ execvp(argv[ci],&argv[ci]); perror("execvp"); _exit(127); }
    int st=0; waitpid(pid,&st,0);
    clock_gettime(CLOCK_MONOTONIC,&t1); snapshot(e);

    double secs=(t1.tv_sec-t0.tv_sec)+(t1.tv_nsec-t0.tv_nsec)/1e9;
    uint64_t inst=e[inst_idx]-s[inst_idx], cyc=e[cyc_idx]-s[cyc_idx];
    printf("\n=== System-wide PMU deltas over child run (%.3f s) ===\n", secs);
    printf("instructions retired : %llu\n", (unsigned long long)inst);
    printf("active cycles        : %llu\n", (unsigned long long)cyc);
    printf("IPC (inst/cycle)     : %.4f\n", cyc?(double)inst/cyc:0.0);
    printf("avg active-GHz-equiv : %.3f\n", cyc/secs/1e9);
    return 0;
}
```

### A.4 `ipc_timeline` — time-resolved IPC with P/E split

Same setup and calibration, but **samples every 0.5 s** while the child runs. It computes
**per-core** deltas, classifies each core as P (logical 6–9, the 4 "Super" cores) or E,
flags a core "active" if its cycle delta exceeds ~5% of a 4 GHz core, and prints
`t IPC_all GHz_all Pcores IPC_P Ecores IPC_E`. The `GHz_all` column (total active
cycles/sec) reveals how many cores are busy and at what clock — this is what exposed the
single→multi-core transition, the all-core downclock, and the memory-bandwidth wall.
A `-o FILE` option keeps the timeline out of the child's stdout.

```c
// ipc_timeline.c — time-resolved IPC with P/E split via kperf/kpc fixed counters.
// Build: clang -O2 -o ipc_timeline ipc_timeline.c   Run: sudo ./ipc_timeline [-o file] -- <cmd>
#include <dlfcn.h>
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <unistd.h>
#include <stdbool.h>
#include <sys/wait.h>
#include <sys/sysctl.h>
#include <time.h>

#define KPC_CLASS_FIXED_MASK (1u << 0)
#define KPC_MAX (32 * 64)
typedef int (*fn_force)(int); typedef int (*fn_setc)(uint32_t);
typedef uint32_t (*fn_cnt)(uint32_t); typedef int (*fn_get)(bool,uint32_t,int*,uint64_t*);
static fn_force kpc_force_all_ctrs_set; static fn_setc kpc_set_counting;
static fn_cnt kpc_get_counter_count;    static fn_get  kpc_get_cpu_counters;
static int g_ncpu, g_fixed, g_npcore = 4;   // last g_npcore logical cpus are P-cores
static int rawsnap(uint64_t *b){ int c=0; return kpc_get_cpu_counters(true,KPC_CLASS_FIXED_MASK,&c,b); }
static double now_s(void){ struct timespec t; clock_gettime(CLOCK_MONOTONIC,&t); return t.tv_sec+t.tv_nsec/1e9; }

int main(int argc, char **argv){
    int ci=-1; const char *ofile=NULL;
    for(int i=1;i<argc;i++){ if(!strcmp(argv[i],"--")){ci=i+1;break;}
        if(!strcmp(argv[i],"-o")&&i+1<argc){ofile=argv[i+1];i++;} }
    if(ci<0||ci>=argc){ fprintf(stderr,"usage: %s [-o file] -- <cmd> [args]\n",argv[0]); return 2; }
    FILE *out = ofile?fopen(ofile,"w"):stdout; if(!out){perror("fopen");return 1;}

    void *h=dlopen("/System/Library/PrivateFrameworks/kperf.framework/kperf",RTLD_LAZY);
    if(!h){fprintf(stderr,"dlopen: %s\n",dlerror());return 1;}
    kpc_force_all_ctrs_set=(fn_force)dlsym(h,"kpc_force_all_ctrs_set");
    kpc_set_counting=(fn_setc)dlsym(h,"kpc_set_counting");
    kpc_get_counter_count=(fn_cnt)dlsym(h,"kpc_get_counter_count");
    kpc_get_cpu_counters=(fn_get)dlsym(h,"kpc_get_cpu_counters");
    if(!kpc_force_all_ctrs_set||!kpc_set_counting||!kpc_get_counter_count||!kpc_get_cpu_counters){
        fprintf(stderr,"dlsym failed\n");return 1;}

    size_t len=sizeof(g_ncpu); sysctlbyname("hw.logicalcpu",&g_ncpu,&len,NULL,0);
    if(kpc_force_all_ctrs_set(1)){fprintf(stderr,"force_all_ctrs_set failed (root?)\n");return 1;}
    g_fixed=kpc_get_counter_count(KPC_CLASS_FIXED_MASK);
    if(kpc_set_counting(KPC_CLASS_FIXED_MASK)){fprintf(stderr,"set_counting failed (root?)\n");return 1;}

    uint64_t a[KPC_MAX]={0},b[KPC_MAX]={0};            // calibrate inst vs cyc index
    rawsnap(a);
    { volatile uint64_t x=1,y=2,z=3,w=4; for(uint64_t i=0;i<200000000ULL;i++){x++;y++;z++;w++;} (void)(x+y+z+w);}
    rawsnap(b);
    uint64_t s0=0,s1=0; for(int c=0;c<g_ncpu;c++){s0+=b[c*g_fixed]-a[c*g_fixed]; s1+=b[c*g_fixed+1]-a[c*g_fixed+1];}
    int inst=(s1>s0)?1:0, cyc=inst^1;
    fprintf(stderr,"# ncpu=%d fixed=%d inst_idx=%d (P-cores=last %d)\n",g_ncpu,g_fixed,inst,g_npcore);

    double interval=0.5; uint64_t prev[KPC_MAX]={0}, cur[KPC_MAX]={0};
    rawsnap(prev); double t0=now_s(), tprev=t0;
    pid_t pid=fork();
    if(pid==0){ execvp(argv[ci],&argv[ci]); perror("execvp"); _exit(127); }

    fprintf(out,"# t(s)  IPC_all  GHz_all  Pcores  IPC_P  Ecores  IPC_E\n");
    uint64_t tot_i=0, tot_c=0; int status, done=0;
    while(!done){
        struct timespec ts={0,(long)(interval*1e9)}; nanosleep(&ts,NULL);
        if(waitpid(pid,&status,WNOHANG)==pid) done=1;
        rawsnap(cur); double t=now_s(), dt=t-tprev;
        uint64_t di_all=0,dc_all=0,di_p=0,dc_p=0,di_e=0,dc_e=0; int actP=0,actE=0;
        for(int c=0;c<g_ncpu;c++){
            uint64_t dci=cur[c*g_fixed+inst]-prev[c*g_fixed+inst];
            uint64_t dcc=cur[c*g_fixed+cyc]-prev[c*g_fixed+cyc];
            di_all+=dci; dc_all+=dcc;
            int isP=(c>=g_ncpu-g_npcore), active=dcc>(uint64_t)(4e9*dt*0.05);
            if(isP){di_p+=dci;dc_p+=dcc;if(active)actP++;} else{di_e+=dci;dc_e+=dcc;if(active)actE++;}
        }
        tot_i+=di_all; tot_c+=dc_all;
        fprintf(out,"%6.2f  %6.3f  %6.2f  %4d  %6.3f  %4d  %6.3f\n",
            t-t0, dc_all?(double)di_all/dc_all:0, dc_all/dt/1e9,
            actP, dc_p?(double)di_p/dc_p:0, actE, dc_e?(double)di_e/dc_e:0);
        fflush(out); memcpy(prev,cur,sizeof(uint64_t)*g_ncpu*g_fixed); tprev=t;
    }
    fprintf(out,"\n=== OVERALL ===\ninstructions: %llu\ncycles: %llu\nIPC: %.4f\nwall: %.1fs\n",
        (unsigned long long)tot_i,(unsigned long long)tot_c, tot_c?(double)tot_i/tot_c:0, now_s()-t0);
    return 0;
}
```

### A.5 Tool limitations
- **Root required** (privileged counter config).
- **System-wide**, not thread-isolated — minor background contamination possible.
- **Fixed counters only** → IPC, no cache/branch breakdown (needs `kperfdata`/`kpep`).
- **`kperf` is private** and version-sensitive (validated on macOS 26.4.1).
- **`GHz_all` is an active-cycle proxy**, not a frequency-register read.
- **P/E core indices hard-coded** from the observed layout (logical 0–5 = E, 6–9 = P).

---

## Appendix B — Raw measurement data

### B.1 Calibration (per run)
| Run | fixed[0] Δ (cycles) | fixed[1] Δ (instr) | inst_idx | calib IPC |
|---|---|---|---|---|
| sysbench overhead | 721,022,466 | 3,202,307,041 | 1 | 4.44 |
| sysbench real prime | 790,545,962 | 3,347,540,021 | 1 | 4.23 |

### B.2 sysbench aggregate (`ipc_wrap`, 10 s, 1 thread)
| Build | instructions | active cycles | IPC | active-GHz |
|---|---|---|---|---|
| Homebrew (overhead loop) | 164,229,921,058 | 69,081,278,950 | 2.3773 | 6.898 |
| Patched real prime loop | 99,263,750,449 | 40,414,719,261 | 2.4561 | 4.039 |

### B.3 Geekbench 6 aggregate (`ipc_wrap`, full `--cpu`)
| metric | value |
|---|---|
| wall | 320.080 s |
| instructions | 3,800,999,162,195 |
| active cycles | 1,779,015,635,942 |
| IPC | 2.1366 |
| active-GHz | 5.558 |

### B.4 Geekbench 6 timeline regime stats (`ipc_timeline`, 635 samples / 320 s)
| Regime | % of time | IPC_all | IPC_P | IPC_E | mean GHz_all |
|---|---|---|---|---|---|
| Single-core-ish (GHz<7) | 81% | 2.108 | 2.873 (range 1.05–6.15) | — | — |
| Multi-core (GHz≥12) | 13% | 2.092 | 2.603 | 1.886 | 16.4 |
| ↳ memory-bound (IPC<1.6) | — | 1.32 | — | — | 17.0 |
| ↳ compute-bound (IPC≥2.5) | — | 2.92 | — | — | 15.7 |
| Peak observed | — | — | **6.15** | 2.94 | 19.88 |
| Cycle-weighted overall (validation) | — | **2.09** | — | — | 5.58 |

---

## Appendix C — sysbench dead-code-elimination case study

The Homebrew `sysbench 1.0.20` CPU test produced an implausible ~16M events/s. Root cause:
the prime loop's result `n` is never used, so the compiler deletes the whole loop.

### C.1 Throughput vs work (proof of elimination)
| `--cpu-max-prime` | Homebrew (stripped) | Patched `-O3` (live) |
|---|---|---|
| 100 | 16,034,393 ev/s | — |
| 2,000 | 15,961,921 ev/s | 89,031 ev/s |
| 20,000 | 15,905,494 ev/s | 3,069 ev/s |
| 200,000 | 15,843,665 ev/s | 137 ev/s |

Homebrew throughput is flat across a 2000× work change → loop not executing. Patched
throughput scales ≈ `prime^1.5` → real trial-division running.

### C.2 Disassembly — stock `cpu_execute_event` (even at `-O3 -flto`)
```asm
_cpu_execute_event:
    mov   w0, #0x0
    ret
```

### C.3 The fix (one line before `return 0;`)
```c
__asm__ volatile("" : : "r"(n) : "memory");   // make n observable; loop survives -O3
```

### C.4 Disassembly — patched (annotated)
```asm
adrp/ldr w8 = max_prime ; cmp w8,#4 ; b.lo skip
ucvtf d0,x10 ; fsqrt d0,d0          ; t = sqrt((double)c)
and  x11,x10,#1                     ; parity test (l==2 special-cased)
fmov d1,#2.0 ; fcmp d0,d1 ; ccmp x11,#0,#4,ge ; fused (t>=2)&&(c odd)
b.eq <prime-check>                  ; even c -> skip inner loop
... inner loop ...
ucvtf d1,x11 ; fcmp d0,d1 ; b.lt <prime-check>  ; l>t -> prime
udiv x12,x10,x11 ; msub x12,x12,x11,x10         ; r = c % l (no modulo insn)
add  x11,x11,#1 ; cbnz x12,<inner>              ; r!=0 keep going; r==0 break (unpredictable)
<prime-check>: fcmp d0,d1 ; cinc x9,x9,mi       ; if (l>t) n++ (branchless)
```
The `cbnz` on the remainder is the unpredictable branch responsible for the 27% Discarded
cycles. Modulo is `udiv`+`msub`; the prime check is branchless via `cinc`.

---

## Appendix D — Apple-Silicon codegen details

- **`clang -mcpu=native` → `-target-cpu apple-m4`** (no M5 model in this LLVM).
- **Feature flags:** `+aes +crc +dotprod +fp16fml +fullfp16 +lse +sha2 +sha3` (+more).
- **LSE atomics present in a real binary:** `swp`×20, `ldadd`×2, `cas`×1; the baseline
  refuses to emit legacy `ldxr`/`stxr` retry loops (mandatory LSE on this target).
- **Atomic codegen example** (`atomic_fetch_add`): `mov w8,#1 ; ldaddal x8, x0, [x0]`.
- **Not emitted:** Apple AMX / ARM SME (no public clang path); no M5-specific opcodes.

---

## Appendix E — Full reproduction

```bash
# Hardware facts
sysctl hw.memsize hw.pagesize hw.cachelinesize machdep.cpu.brand_string hw.model
for L in 0 1; do sysctl hw.perflevel$L.name hw.perflevel$L.physicalcpu \
  hw.perflevel$L.l1dcachesize hw.perflevel$L.l2cachesize hw.perflevel$L.cpusperl2; done

# Build the PMU tools (no root to build)
clang -O2 -o ipc_wrap     ipc_wrap.c
clang -O2 -o ipc_timeline ipc_timeline.c

# Aggregate IPC of any command (root)
sudo ./ipc_wrap -- <command> [args]

# Time-resolved IPC + P/E split, written to a file (root)
sudo ./ipc_timeline -o timeline.txt -- <command> [args]

# Top-down bottleneck breakdown (no root)
xctrace record --template 'CPU Counters' --time-limit 6s --output t.trace --launch -- <command>
xctrace export --input t.trace \
  --xpath '/trace-toc/run[@number="1"]/data/table[@schema="CounterMetricAggregatedForProcess"]'

# What -mcpu=native resolves to
echo 'int x;' | clang -mcpu=native -xc - -### 2>&1 | tr ' ' '\n' | grep -i target-cpu
```

---

## Appendix F — Raw `sysctl` (selected)

```
hw.model:                  Mac17,3
machdep.cpu.brand_string:  Apple M5
hw.cpufamily:              492472296    hw.cpusubfamily: 2
hw.ncpu/physical/logical:  10 / 10 / 10  (no SMT)
hw.nperflevels:            2
hw.memsize:                34359738368  (32 GiB)
hw.pagesize:               16384        hw.cachelinesize: 128
hw.tbfrequency:            24000000

perflevel0 (Super / P):    4 cores  L1i 196608  L1d 131072  L2 16777216  cpusperl2 4
perflevel1 (Efficiency/E): 6 cores  L1i 131072  L1d  65536  L2  6291456  cpusperl2 6
```
