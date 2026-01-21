# Lecture-1

- **Course Book:** Programming Massively Paralle Processors: Hands-On Approach
- **Reading:** Chapter-1 from Book

## Processor Trends

![CPU Growth](./assets/lec-1/cpu_growth_chart.jpg)

- **Moore's Law:** transistor counts doubling every x years
  - Transistor are becoming small, hence we can fit more of them in same area.

- Cpu frequency has plateaued.
  - We cant turn them on/off faster. It will produce so much heat.
  - Most cpu growth is happening in adding more cores.
  - Single core perf has increased little due to improved design (low heat generation leading to higher base clock) and more number of transistors.

## CPU vs GPU Design Differences

![CPU vs GPU](./assets/lec-1/cpu_gpu_comparison.jpg)

- Cpu has latency oriented design.
  - Finish task very fast. Large ALU. More cache to avoid cache miss.

- Gpu has throughput oriented design.
  - Can do many tasks together but slowly. Small but high number of ALU.
  - Massive threading to makeup for higher latency.
