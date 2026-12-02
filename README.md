# C++ Concurrency Atomics Interview: What Do relaxed, acquire, release, and seq_cst Actually Guarantee? Weak vs. Strong CAS, the ABA Problem, and Why Your Atomic Counter Still Loses Updates (Plus a Prep-Tool Pick with Verified Pricing)

Search for C++ concurrency and atomics interview questions and you'll mostly find lists of a hundred-plus questions with one-line answers. The interviewers at trading firms, game studios, and systems teams who actually ask these questions want something different. They probe one thing in particular, precisely because few candidates answer it cleanly: what do `memory_order_relaxed`, `acquire`, `release`, and `seq_cst` mean? The precise answer has three layers — what the C++ memory model guarantees, what the compiler is then allowed to do, and what the processor physically does — and this guide works through all three, plus the CAS details, the trap questions, and the C++20 additions. At the end: what's worth paying for in prep, with prices checked against AlgoMonster's own pages rather than recycled blog numbers.

> **Quick take on prep tools:** the coding rounds still decide the offer for most candidates, and structured pattern practice is the highest-leverage purchase. AlgoMonster Pro costs **$99/year** (billed annually, displayed as roughly $8.25 a month) and covers about 48 templates and 300 curated problems; the **Lifetime plan is $189 one-time** against a $378 list price. It teaches algorithm patterns, so pair it with this guide for the C++ concurrency material, which it does not cover. 👉 [See AlgoMonster's current plans and pricing](https://algo.monster/subscribe?fpr=li69)

## Plans and prices (verified against AlgoMonster's own pages)

| Plan | Price | Billing | What you get | Get it |
| --- | --- | --- | --- | --- |
| Free | $0 | — | Limited AI assistant usage, community support | [See plans](https://algo.monster/subscribe?fpr=li69) |
| Pro | $99 (displayed as ~$8.25/mo) | Annual | ~48 templates, 300 curated problems, pattern flowchart, speedrun drills, company question banks, low-level design course, AI coding interview practice, AI teaching assistant, Discord | [Start with Pro annual](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | $189 (list price $378) | One-time | Everything in Pro, permanent access, free updates | [View the Lifetime plan](https://algo.monster/special-offer?fpr=li69) |

Two things to know before you click anything:

- Specialized courses built with external partners, such as Quant SWE Interview Prep, are sold separately. If you're targeting quant shops, don't assume that content is bundled.
- The pricing moves around. Third-party reviews have quoted $149/year and $459 for lifetime at various points. The figures above come from checks of AlgoMonster's own subscribe page as of October 2026, but confirm the live number before paying. 👉 [Confirm today's price](https://algo.monster/subscribe?fpr=li69)

## The question they actually ask: four memory orders in three layers

Six memory orders exist: `relaxed`, `consume`, `acquire`, `release`, `acq_rel`, and `seq_cst` (the default and strongest). A one-word-per-order answer fails. What works is the three-layer structure:

1. **What the C++ memory model guarantees.** `relaxed` guarantees atomicity plus one modification order per variable: every thread agrees on the order of writes to a single atomic variable, nothing more. A `release` store that is read by an `acquire` load makes everything sequenced before the store happen before everything sequenced after the load — that's the happens-before edge that lets you safely publish data through a flag. `seq_cst` keeps all of that and adds a single total order across all seq_cst operations in the program. `consume` is data-dependency ordering and is rarely used in practice; `acq_rel` combines acquire and release and applies to read-modify-write operations.
2. **What the compiler is then allowed to do.** Compilers reorder and optimize aggressively, and the weaker the ordering, the more freedom they get. Your correctness comes from the C++ rules, not from what the generated assembly happens to do today.
3. **What the processor does.** x86 and ARM differ enough that code which passes every test on an x86 server can fail on an ARM one. More on that below.

If you can give this three-layer answer unprompted, you've already separated yourself from most of the field.

## The counter trap: atomics without a data race can still be wrong

A common interview exercise counts a million increments several ways. Plain `i++` on a shared `int` is a data race, undefined behavior. Switching to `std::atomic<int>` and writing `x = x + 1` removes the data race — every individual operation is atomic — but the expression combines a load, an add, and a store as three separate operations, and two threads can interleave between them. Updates get lost. The behavior is fully defined and the answer is simply wrong.

That failure is a race condition, not a data race, and it's invisible to ThreadSanitizer. TSan detects data races on memory accesses; it cannot tell you that your logically correct atomic operations produced a logically wrong result. The fix is a single read-modify-write: `fetch_add`, or a CAS loop when the update is more complex than arithmetic. Know this distinction cold. "My code passes TSan" is not the same as "my code is correct," and interviewers use exactly this gap to sort candidates.

## The trap question: `++x` and `if (x == 1)`

Here's a version of a question that has tripped up plenty of experienced engineers (it circulated as a Stack Overflow puzzle in 2022):

cpp
std::atomic<int> x = 0;
// thread 2:        // thread 1:
++x;                 if (x == 1) do_something();


Both operations use the default `seq_cst` ordering. Can thread 1 fail to see thread 2's increment and read a "stale" 1 — or, worse, can *both* threads fail their test?

The answer is that both tests can fail, even with seq_cst everywhere. There are six interleavings to consider, and one of them is: both increments run before either test. Both threads then read 2, neither test passes. A test only passes when its own thread's increment has happened and the other thread's hasn't, and nothing in the standard guarantees that window is hit. Most runs you'll see exactly one thread pass; occasionally you get unlucky and neither does.

The fix is to make the increment and the test a single operation:

cpp
if (++x == 1) do_something();   // exactly one thread sees 1


Because increment-and-read is now one atomic RMW, two threads cannot both observe `x` becoming 1. One caveat worth volunteering in an interview: this does not make a reliable "run only once" mechanism. The first thread can enter the `if` while the second skips it and runs past into subsequent code before the first thread finishes. If the once-only code must complete before dependent code runs, you need `std::call_once` or a mutex, not a bare atomic.

## Why the same code behaves differently on x86 and ARM

x86-64 is a Total Store Order machine. Plain `mov` loads and stores already carry acquire and release semantics in practice, so most atomics compile to nothing special. Only a seq_cst pure store pays real cost, typically an `xchg` instruction, because enforcing the StoreLoad ordering is the expensive part. Atomic read-modify-writes are already full barriers at the x86 assembly level; the architecture can't do anything weaker.

AArch64 is weakly ordered. Acquire and release compile to `ldar` and `stlr`, and relaxed message passing — a producer writing data with `relaxed`, a consumer reading a flag with `relaxed` — genuinely fails on ARM litmus tests. This is why the three-layer answer matters: your x86 CI rig validates nothing about ARM behavior, the compiler reorders code too, and real verification means C++ rules plus ThreadSanitizer, not tests on one processor. Mentioning `mov` versus `xchg` versus `ldar`/`stlr` in your answer is the kind of concrete detail that ends the follow-up questions.

## compare_exchange: weak vs. strong, and the ABA problem

`compare_exchange_strong` does one thing atomically: if the atomic's value equals `expected`, it stores `desired` and returns true. If not, it refreshes `expected` with the current value and returns false. Since failure updates `expected`, a retry loop needs no extra reload.

`compare_exchange_weak` can fail spuriously: even when the values are equal, it may report failure. On some architectures (those built on load-linked/store-conditionals) this is cheaper, which is why weak exists. The selection rule is simple: in a loop that retries on failure anyway, use `weak`; when a spurious failure is expensive and you'd rather not loop, use `strong`.

The ABA problem follows: a value goes A → B → A, and your CAS sees the same value it expected while missing the intervening change entirely. Solutions include tagged pointers (a version counter packed alongside the pointer), hazard pointers, or an algorithm design where the weak CAS loop tolerates the intermediate state. Naming ABA and at least one solution is usually what the interviewer wants; being able to sketch when tagged pointers actually help is what gets you the follow-up.

## Is std::atomic always lock-free?

No, and this is a guaranteed curveball. `std::atomic_flag` is the only type the standard requires to be lock-free; it supports just `clear` and `test_and_set` (which returns the old value). Every other specialization — integral, pointer, floating point, user-defined — is permitted to use an internal lock, and you check at runtime with `is_lock_free()`. Notably, `std::atomic<std::shared_ptr>` and `atomic<weak_ptr>`, added in C++20, are currently implemented with lock mechanisms in practice.

Related C++11 trivia that comes up: a `shared_ptr`'s control block (the reference count) has been thread-safe since C++11, but the managed object itself is not. Two threads incrementing the count of the same `shared_ptr` is fine; two threads writing the pointed-to object is a data race.

C++20 also added `wait`, `notify_one`, and `notify_all` to atomics: `wait(val)` blocks while the atomic equals `val` and wakes on notify. You can build a producer-consumer queue around a single `atomic<bool>` plus a non-atomic data vector, no mutex or condition variable involved — a nice thing to mention if the interviewer asks how atomics relate to the higher-level threading facilities.

A brief word on fences since they appear in senior-level question lists: `std::atomic_thread_fence` establishes ordering without any atomic variable, and a fence of a given memory order is stronger than the same order carried by an atomic operation itself.

## When lock-free is the wrong answer

The strongest candidates in these interviews talk themselves out of lock-free code. A mutex is the right tool for protecting an invariant that spans several variables; `std::atomic` handles a single counter, flag, or pointer without a lock. Reach for lock-free only when a mutex has been measured to be the problem, and support any performance claim with a benchmark — the standing rule in this field is that you never guess about performance.

Fedor Pikus's CppCon framing is worth borrowing: every explicit atomic operation is a message to two audiences at once. To the reader it says "pay attention, something very unusual is going on here." To the compiler and hardware it says "do exactly this, as fast as possible." Atomics made portable lock-free programming possible, and they made a large class of subtle bugs possible in the same stroke.

## What to actually spend money on

For the algorithmic rounds that determine most offers, the prep landscape looks like this. LeetCode is an unstructured bank of 3,000+ problems with a Premium subscription; it works well for volume once patterns already click for you. NeetCode Pro is a video-led curated roadmap. AlgoMonster takes a different angle: it teaches the patterns themselves, gives you a flowchart that maps a new problem to the pattern it needs, and drills recall with its speedrun format. Ex-Google engineers built it, and independent reviewers consistently position it for beginners and time-constrained candidates — the 4-to-8-week window, not the year-long grind.

The honest limitation: AlgoMonster has no C++ concurrency or atomics question bank. System design coverage is also limited. That's precisely why this guide exists — for the concurrency material, work through the sections above and practice the litmus tests and CAS loops with ThreadSanitizer on your own machine. For the coding rounds, though, the pattern-based structure is what people pay for, and at $99/year it undercuts most alternatives. 👉 [Browse AlgoMonster's Pro plan and curriculum](https://algo.monster/subscribe?fpr=li69)

## FAQ

**Do atomic operations default to seq_cst?**
Yes. Defaulting to the strongest ordering is safe, and on x86-64 the cost is mostly limited to seq_cst pure stores. A solid interview answer is: start with seq_cst, then downgrade specific operations to acquire/release or relaxed once you can prove the weaker guarantee suffices.

**Is answering "just use seq_cst everywhere" acceptable?**
As a starting point, yes. It fails as a final answer only if you can't say what you'd be giving up — namely the total order — and when relaxed is legitimately fine, such as a statistics counter where only the final value matters.

**Does ThreadSanitizer prove my lock-free code correct?**
No. TSan catches data races. Lost updates built entirely from atomic operations, like the `x = x + 1` case above, produce no TSan report at all.

**Is the AlgoMonster free tier enough?**
The free tier includes limited AI assistant usage and community support. It's enough to sample the teaching style; the templates library, curated problems, and speedrun drills sit behind Pro.

## Which plan, and what to check before paying

- **Only need the concurrency material in this guide:** buy nothing. Work through the examples with ThreadSanitizer and a cross-compile to ARM if you can.
- **Preparing coding interviews with limited time:** Pro annual at **$99/year**. It's the entry point most people actually need.
- **Expecting multiple application cycles, or allergic to subscriptions:** the Lifetime plan at **$189** against a $378 list price pays for itself versus 2+ years of annual billing.
- **Before paying, confirm two things:** the live price on AlgoMonster's own page (third-party quotes have diverged), and whether any partner course you want, like Quant SWE Interview Prep, costs extra.

👉 [Start with Pro annual, or check the Lifetime plan](https://algo.monster/special-offer?fpr=li69) — then get back to drilling `compare_exchange_weak` until the ABA answer is reflexive.
