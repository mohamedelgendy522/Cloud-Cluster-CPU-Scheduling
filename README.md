<div align="center">

# ☁️ Cloud Cluster CPU Scheduling

### A two-tier, aging-aware CPU scheduler simulator, written in pure Java

*Fast jobs get fast service. Slow jobs never get forgotten.*

![Java](https://img.shields.io/badge/Java-11%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-2ea44f?style=for-the-badge)
![Scheduler](https://img.shields.io/badge/scheduler-Round%20Robin%20%2B%20Priority%20%2B%20Aging-blue?style=for-the-badge)
![Type](https://img.shields.io/badge/type-OS%20course%20project-8250df?style=for-the-badge)

</div>

---

## 📖 Table of Contents

1. [The Story](#-the-story)
2. [The Big Idea](#-the-big-idea)
3. [How a Process Lives and Dies](#-how-a-process-lives-and-dies)
4. [Aging: How Nobody Starves](#-aging-how-nobody-starves)
5. [Inside the Clock Loop](#-inside-the-clock-loop)
6. [Architecture](#-architecture)
7. [Worked Example 1: Watching It Think](#-worked-example-1-watching-it-think)
8. [Worked Example 2: With Context Switching](#-worked-example-2-with-context-switching)
9. [Project Structure](#-project-structure)
10. [Getting Started](#-getting-started)
11. [Using It With Your Own Processes](#-using-it-with-your-own-processes)
12. [Design Notes and Known Limits](#-design-notes-and-known-limits)
13. [The Team](#-the-team)

---

## 🎬 The Story

Picture a busy cloud cluster. Thousands of jobs knock on the door of a single CPU: a two-second health check, a ten-minute report, a log cleaner, a user request that must feel instant.

The CPU can only do **one thing at a time**. So somebody has to decide, every single tick of the clock, *who runs next*.

Every simple answer breaks something:

| Strategy | What goes wrong |
|---|---|
| **First come, first served** | One huge job at the front makes everyone wait behind it (the convoy effect). |
| **Shortest job first** | Short jobs fly, but long jobs can wait forever. |
| **Pure priority** | Low-priority jobs may never see the CPU. |
| **Pure round robin** | Fair, but it ignores how important or how long a job is. |

So we built something that borrows the best part of each.

**ACS** is a two-tier scheduler. Every new process gets a quick, fair first turn in a **Round Robin** tier. If it does not finish within its quantum, it drops into a **Priority** tier where it waits for its turn, and the longer it waits, the more important it becomes. 

Fast jobs finish early. Long jobs are never abandoned. And the CPU is always doing something useful.

This repository is the simulator that proves it works: you give it processes, and it narrates, tick by tick, exactly what the CPU is doing and what every queue looks like.

---

## 💡 The Big Idea

```mermaid
flowchart LR
    NEW(["🆕 New process arrives"]) --> T1

    subgraph T1["🔵 TIER 1: Round Robin"]
        direction TB
        Q1["FIFO queue<br/>everyone gets one quantum"]
    end

    subgraph T2["🟠 TIER 2: Non-preemptive Priority + Aging"]
        direction TB
        Q2["Priority list<br/>lowest number wins<br/>waiting makes you stronger"]
    end

    T1 -->|"quantum used up,<br/>work still left"| T2
    T1 -->|"finished inside quantum"| DONE
    T2 -->|"runs to completion"| DONE(["✅ Finished"])

    CPU{{"🖥️ CPU"}}
    T1 -. "dispatched first" .-> CPU
    T2 -. "dispatched only when<br/>Tier 1 is empty" .-> CPU

    style T1 fill:#e7f1ff,stroke:#1f6feb,color:#000
    style T2 fill:#fff1e0,stroke:#d9822b,color:#000
    style DONE fill:#e6ffed,stroke:#2ea44f,color:#000
    style NEW fill:#f3e8ff,stroke:#8250df,color:#000
```

Three rules run the whole thing:

1. **Tier 1 always goes first.** The CPU only looks at Tier 2 when Tier 1 is empty.
2. **One quantum, then you move down.** A process that is still unfinished after its quantum is demoted to Tier 2.
3. **Tier 2 is non-preemptive and ages.** Once a Tier 2 process starts, it runs to the end. While it waits, its priority number shrinks (which means higher priority), so it cannot starve.

---

## 🧬 How a Process Lives and Dies

Every process carries its own little life story: arrival, burst time, a priority, and live counters the scheduler updates as time passes.

```mermaid
stateDiagram-v2
    [*] --> Arrived: arrival time reached
    Arrived --> Tier1Queue: added to Round Robin queue

    Tier1Queue --> RunningT1: dispatched by CPU
    RunningT1 --> Finished: remaining time = 0
    RunningT1 --> Tier2Queue: quantum used and work remains

    Tier2Queue --> Tier2Queue: aging improves priority every 4 ticks
    Tier2Queue --> RunningT2: Tier 1 empty and best priority

    RunningT2 --> Finished: runs to completion
    Finished --> [*]

    state "Running (Tier 1)" as RunningT1
    state "Running (Tier 2)" as RunningT2
    state "Waiting in Tier 1" as Tier1Queue
    state "Waiting in Tier 2" as Tier2Queue
```

---

## ⏳ Aging: How Nobody Starves

The scheduler uses the convention **lower number = higher priority**.

While a process waits in Tier 2, it gets a little more important every **4 ticks**:

```
effectivePriority = max(0, initialPriority - floor(waitingTimeInTier2 / 4))
```

```mermaid
flowchart LR
    A["⏱️ Just demoted<br/>priority = 4"] -->|"+4 ticks waiting"| B["priority = 3"]
    B -->|"+4 ticks"| C["priority = 2"]
    C -->|"+4 ticks"| D["priority = 1"]
    D -->|"+4 ticks"| E["priority = 0<br/>🏆 can't go any higher"]

    style A fill:#fff1e0,stroke:#d9822b,color:#000
    style E fill:#e6ffed,stroke:#2ea44f,color:#000
```

No matter how low a process starts, if it waits long enough it eventually outranks everything else in the tier. That is the whole anti-starvation guarantee.

The process that is currently running in Tier 2 is skipped by aging, so it keeps its priority until it finishes.

---

## ⚙️ Inside the Clock Loop

The simulation is a **discrete clock**. It moves forward one tick at a time, and every tick follows the same routine:

```mermaid
flowchart TD
    S(["⏰ Tick t"]) --> A["1. Enqueue processes whose<br/>arrival time == t into Tier 1"]
    A --> B["2. Apply aging to Tier 2"]
    B --> C{"CPU free?"}
    C -->|"yes"| D["3. Dispatch:<br/>Tier 1 first, else best of Tier 2"]
    C -->|"no"| E
    D --> CS{"different process<br/>than last time?"}
    CS -->|"yes"| CS2["Start context switch<br/>(costs N ticks)"]
    CS -->|"no"| E
    CS2 --> E["4. Print the snapshot<br/>CPU + both queues"]
    E --> F{"In a context switch?"}
    F -->|"yes"| G["Burn one CS tick"]
    F -->|"no, process running"| H["Run it for one tick"]
    F -->|"no, nothing to run"| I["Stay IDLE"]
    H --> J{"Finished?"}
    J -->|"yes"| K["Record completion time"]
    J -->|"no, Tier 1 quantum used"| L["Demote to Tier 2"]
    J -->|"no, keep going"| N
    G --> N(["t = t + 1"])
    I --> N
    K --> N
    L --> N

    style S fill:#f3e8ff,stroke:#8250df,color:#000
    style N fill:#f3e8ff,stroke:#8250df,color:#000
```

A tick that starts at time `t` ends at `t + 1`, so a process that uses the very last unit of its quantum and also finishes is recorded as **finished**, not demoted.

---

## 🏗️ Architecture

```mermaid
classDiagram
    direction LR

    class Scheduler {
        <<abstract>>
        +simulate(processes, contextSwitch, quantum)*
        +printMetrics(processes)
    }

    class ACS {
        -RoundRobinTier tier1
        -NonPreemptivePriorityTier tier2
        -Process currentProcess
        -int currentTime
        +simulate(processes, contextSwitch, quantum)
    }

    class PreemptiveSJF {
        +simulate(processes, contextSwitch, quantum)
    }

    class RoundRobinTier {
        -Queue~Process~ queue
        -int quantum
        +add(p)
        +pollNext()
        +shouldDemote(p, quantumUsed)
        +getQueueState(running)
    }

    class NonPreemptivePriorityTier {
        -List~Process~ queue
        -int agingInterval = 4
        +addDemotedProcess(p, time)
        +getNextProcess(time)
        +executeOneTick(p)
        +applyAging(time)
    }

    class Process {
        +name
        +arrivalTime
        +burstTime
        +initialPriority
        +effectivePriority
        +remainingTime
        +currentTier
        +completionTime
        +turnaroundTime
        +waitingTime
    }

    Scheduler <|-- ACS
    Scheduler <|-- PreemptiveSJF
    ACS *-- RoundRobinTier
    ACS *-- NonPreemptivePriorityTier
    RoundRobinTier o-- Process
    NonPreemptivePriorityTier o-- Process
```

| Class | Role |
|---|---|
| `Process` | The data record for one job. Holds the inputs (arrival, burst, priority) and everything the scheduler tracks while running it. |
| `Scheduler` | Abstract base. Defines `simulate(...)` and implements `printMetrics(...)` (turnaround and waiting times plus averages). |
| `ACS` | The main scheduler. Owns the clock loop, context switching, and the hand-off between tiers. |
| `RoundRobinTier` | Tier 1. A FIFO queue plus the quantum rule that decides when to demote. |
| `NonPreemptivePriorityTier` | Tier 2. Picks the best-priority process, keeps it running until it finishes, and applies aging. |
| `PreemptiveSJF` | A standalone Shortest Remaining Time First scheduler, built as a comparison baseline. |
| `Main` | Runs two ready-made test cases. |

---

## 🔬 Worked Example 1: Watching It Think

**Setup:** quantum = `3`, context switch = `0`

| Process | Arrival | Burst | Priority |
|---|---|---|---|
| P1 | 0 | 4 | 2 |
| P2 | 1 | 7 | 3 |
| P3 | 3 | 2 | 1 |

### The timeline

```
Time:   0   1   2   3   4   5   6   7   8   9  10  11  12  13
        ┌───────────┬───────────┬───────┬───┬───────────────┐
CPU:    │  P1  P1  P1│ P2  P2  P2│ P3  P3│P1 │ P2  P2  P2  P2│
        └───────────┴───────────┴───────┴───┴───────────────┘
Tier:      Tier 1       Tier 1     Tier 1  T2       Tier 2
```

### The plot, scene by scene

- **t = 0 to 3.** P1 arrives and gets the CPU. It uses its whole quantum (3 ticks) but still needs 1 more. It is **demoted to Tier 2**.
- **t = 3 to 6.** P2 (which arrived at 1) runs its quantum and still has 4 left, so it is **demoted too**.
- **t = 6 to 8.** P3, the small and urgent one, needs only 2 ticks. It fits inside the quantum and **finishes in Tier 1**, without ever touching Tier 2.
- **t = 8.** Tier 1 is empty, so the CPU turns to Tier 2. P1 has been waiting for 5 ticks, so aging has pushed its priority from 2 to **1**. It beats P2 (priority 3) and finishes at t = 9.
- **t = 9 to 13.** P2 is the only one left. It runs to the end.

### The result

| Process | Arrival | Finish | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 0 | 9 | 9 | 5 |
| P2 | 1 | 13 | 12 | 5 |
| P3 | 3 | 8 | 5 | 3 |
| **Average** | | | **8.67** | **4.33** |

### What the simulator actually prints

```text
Time 3 | CPU: P2 (Tier 1) | Tier 1: [P2 (remaining: 7, Priority: 3), P3 (remaining: 2, Priority: 1)] | Tier 2: [P1 (remaining: 1, Priority: 2)]
Time 7 | CPU: P3 (Tier 1) | Tier 1: [P3 (remaining: 1, Priority: 1)] | Tier 2: [P1 (remaining: 1, Priority: 1), P2 (remaining: 4, Priority: 3)]
Time 8 | CPU: P1 (Tier 2) | Tier 1: [Empty] | Tier 2: [P1 (remaining: 1, Priority: 1), P2 (remaining: 4, Priority: 3)]
```

Look at `Time 7`: P1's priority in Tier 2 has already aged from `2` to `1`. That is aging, live.

---

## 🔬 Worked Example 2: With Context Switching

Real CPUs pay a price every time they swap processes. ACS models that cost.

**Setup:** quantum = `3`, context switch = `1`

| Process | Arrival | Burst | Priority |
|---|---|---|---|
| P1 | 0 | 5 | 4 |
| P2 | 1 | 6 | 2 |
| P3 | 4 | 4 | 3 |

### The timeline

```
Time:   0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20
        ┌───────────┬───┬───────────┬───┬───────────┬───┬───────────┬───┬───────┬───┬───┐
CPU:    │ P1  P1  P1│CS │ P2  P2  P2│CS │ P3  P3  P3│CS │ P2  P2  P2│CS │ P1  P1│CS │P3 │
        └───────────┴───┴───────────┴───┴───────────┴───┴───────────┴───┴───────┴───┴───┘
Tier:      Tier 1          Tier 1          Tier 1          Tier 2          Tier 2     T2
```

`CS` marks a tick spent switching, where no process makes progress.

### Where the 20 ticks went

```mermaid
pie showData
    title CPU time in Test Case 2 (ticks)
    "P1 running" : 5
    "P2 running" : 6
    "P3 running" : 4
    "Context switching" : 5
```

A quarter of the CPU's time went to switching. That is why a real scheduler tries not to switch too often.

### The result

| Process | Arrival | Finish | Turnaround | Waiting |
|---|---|---|---|---|
| P1 | 0 | 18 | 18 | 13 |
| P2 | 1 | 15 | 14 | 8 |
| P3 | 4 | 20 | 16 | 12 |
| **Average** | | | **16.00** | **11.00** |

---

## 📁 Project Structure

```text
Cloud-Cluster-CPU-Scheduling/
├── src/
│   ├── Main.java                       # Entry point, two ready-made test cases
│   ├── Process.java                    # The process model
│   ├── Scheduler.java                  # Abstract base + metrics printing
│   ├── ACS.java                        # The two-tier scheduler and its clock loop
│   ├── RoundRobinTier.java             # Tier 1
│   ├── NonPreemptivePriorityTier.java  # Tier 2 with aging
│   └── PreemptiveSJF.java              # Baseline scheduler (SRTF)
├── Cloud-Cluster-CPU-Scheduling.iml    # IntelliJ module file
└── README.md
```

---

## 🚀 Getting Started

### Requirements

- **JDK 11 or newer** (any JDK with `javac`)
- No libraries, no build tool, nothing to install

### Compile and run

```bash
# 1. Clone
git clone https://github.com/mohamedelgendy522/Cloud-Cluster-CPU-Scheduling.git
cd Cloud-Cluster-CPU-Scheduling

# 2. Compile everything into an out/ folder
javac -encoding UTF-8 -d out src/*.java

# 3. Run the two built-in test cases
java -cp out Main
```

> **Heads up:** use `javac` as shown above. Running `java src/Main.java` directly will not work, because our class is called `Process` and Java's own `java.lang.Process` gets in the way in single-file mode.

### Or use IntelliJ IDEA

Open the folder as a project (the `.iml` file is included), then run `Main`.

---

## 🧪 Using It With Your Own Processes

Edit `Main.java`, or write your own entry point:

```java
import java.util.ArrayList;
import java.util.List;

public class MyDemo {
    public static void main(String[] args) {
        List<Process> processes = new ArrayList<>();

        //                      name  arrival  burst  priority
        processes.add(new Process("A",  0,       6,     3));
        processes.add(new Process("B",  2,       3,     1));
        processes.add(new Process("C",  4,       9,     2));

        int quantum = 4;         // Tier 1 time slice
        int contextSwitch = 1;   // ticks lost on every process swap

        new ACS().simulate(processes, contextSwitch, quantum);
    }
}
```

Want to compare against the baseline? Swap `new ACS()` for `new PreemptiveSJF()` and the same input runs under Shortest Remaining Time First.

**Input rules** (the simulator checks these for you):

| Parameter | Rule |
|---|---|
| `quantum` | Must be greater than 0 |
| `contextSwitch` | Must be 0 or more |
| `arrivalTime` | Must be 0 or more |
| `burstTime` | Must be greater than 0 |
| `priority` | Any integer. **Lower number = higher priority.** |

Breaking a rule throws an `IllegalArgumentException` with a clear message.

---

## 📝 Design Notes and Known Limits

A few choices worth knowing about before you read the code:

- **The simulator works on a copy.** `ACS.simulate` clones every process first, so your original list is never modified and you can reuse it across schedulers.
- **Simultaneous arrivals keep input order.** If two processes arrive at the same tick, the one listed first enters the queue first.
- **A context switch is charged only when the CPU changes process.** Continuing with the same process, or resuming after idle time, costs nothing.
- **Tier 1 gives each process exactly one quantum.** It is a one-shot slice, not a repeating round robin. After that, the process is handled by Tier 2's priority rules.
- **Tier 2 never preempts.** A new arrival in Tier 1 has to wait for the running Tier 2 process to finish its burst.
- **`PreemptiveSJF` is a standalone baseline.** It is not part of the ACS pipeline.
- **The metrics table** reports arrival, finish, turnaround and waiting time, plus the averages. Response time is tracked inside `Process` (`getResponseTime()`) but is not printed yet.
- **Tests are scenario-based.** The two cases in `Main` are runnable examples you check by eye, not automated unit tests.

### Ideas for next steps

- [ ] Print response time in the metrics table
- [ ] Read processes from a file or from the command line
- [ ] Add JUnit tests with the expected numbers from the examples above
- [ ] Compare ACS and `PreemptiveSJF` side by side on the same input
- [ ] Make the aging interval configurable instead of a fixed 4

---

## 👥 The Team

Built by a team of students as a university operating systems project. Contributors, based on the commit history:

| Contributor | Main contribution |
|---|---|
| [@mohamedelgendy522](https://github.com/mohamedelgendy522) | Repository owner, `PreemptiveSJF` implementation |
| [@A200B5](https://github.com/A200B5) | `Process` model, metrics printing, `RoundRobinTier` |
| [@thimaljabir](https://github.com/thimaljabir) | `NonPreemptivePriorityTier` |
| [@0xlegacy52](https://github.com/0xlegacy52) | `ACS` scheduling clock loop |
| [@Invader6666](https://github.com/Invader6666) | Aging implementation and test cases |

---

<div align="center">

**Built with ☕ and a lot of `System.out.printf`.**

If this helped you understand multilevel scheduling, drop a ⭐

</div>
