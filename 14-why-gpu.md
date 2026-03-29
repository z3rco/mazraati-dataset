# 14. Why GPU?

We need to run 372 billion simulations. A regular computer processor (CPU) can do about 250,000 simulations per second. At that speed, it would take **17 days** to finish.

A graphics card (GPU) does it in **10 minutes**.

## What is a GPU?

Your computer's CPU has 6-12 cores. Each core is powerful and can handle complex tasks independently. It's like having 12 expert chefs in a kitchen — each can cook an entire meal by themselves.

A GPU has 16,000 cores. Each core is much simpler, but there are thousands of them working simultaneously. It's like having 16,000 line cooks — each one can only do one simple task, but they all do it at the same time.

## Why simulations are perfect for GPUs

Our simulation has a property called **embarrassing parallelism**: every simulation is completely independent. The result for "wheat in Blida, winter 2020, iteration #47,832" has nothing to do with "barley in Oran, summer 2019, iteration #891,204." They don't need to communicate or share data.

This means we can give each GPU core its own simulation to run, and all 16,000 run simultaneously. Then we give them the next batch. And the next. No waiting, no coordination.

## The numbers

- **372,096 combinations** (48 wilayas × 51 crops × 2 seasons × ~76 years)
- **1,000,000 iterations each** (Monte Carlo sampling)
- **= 372,096,000,000 total simulations**

Each simulation involves ~200 floating-point operations (9 months × ~20 operations per month). Total: about 74 trillion operations.

The RTX 4090 GPU can perform 80 trillion operations per second. In theory, this should take about 1 second. In practice, memory access, kernel launch overhead, and the complexity of the code bring it to about 10 minutes.

575 million simulations per second. That's what the GPU achieved.

## Why not just use the CPU?

| | CPU (R5 3600) | GPU (RTX 4090) |
|--|--|--|
| Cores | 12 | 16,384 |
| Speed per core | Fast | Slower |
| Total throughput | 250K sims/sec | 575M sims/sec |
| Time for full run | ~17 days | ~10 minutes |
| Cost | Free (own hardware) | ~$0.25/hr rented |

For 10,000 iterations (development/testing), the CPU is fine — it takes 30 minutes. For 1,000,000 iterations (production quality), the GPU is essential.

## How we access the GPU

We don't own an RTX 4090. We rent one from a cloud provider for $0.24/hour. Upload the simulation code, run it for 10 minutes, download the results, and shut it down. Total cost: about $0.04 for the simulation itself.

The most expensive part of this project — 372 billion physics simulations across 76 years of climate history — costs less than a cup of coffee.
