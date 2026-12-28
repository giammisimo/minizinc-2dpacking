# 2D Packing Problem in MiniZinc

A **Constraint Programming (CP)** solution to the **2D Packing Problem**, built with [MiniZinc](https://www.minizinc.org/) for the *Constraint Programming* course at the **University of Parma**.

## Problem Overview

Given a square pallet of size $k \times k$ and identical rectangular boxes of size $x \times y$, find a 2D arrangement that **maximizes the number of boxes** placed on the pallet such that:

- Boxes are placed at integer coordinates with edges parallel to the pallet's sides.
- Boxes may be rotated by 90° ($x \times y$ or $y \times x$).
- No two boxes overlap and no box overflows the pallet boundaries.

For the full assignment requirements see [`specification.md`](specification.md), and for an in-depth discussion of the modeling choices, symmetry breaking, and benchmark results see [`Final_Report.pdf`](Final_Report.pdf).

---

## Repository Structure

```text
.
├── 2dpacking_intervals.mzn   # Main optimized model (symmetry breaking + GCD domain reduction)
├── simple_model.mzn          # Baseline model without symmetry breaking
├── satisfy.mzn               # Satisfaction variant (fixed box count) used for constraint experiments
├── run_bench.py              # Benchmark runner across the 36 standard instances
├── benchplot.py              # Plots benchmark execution times vs. pallet size (k)
├── plot.py                   # Visualizes a MiniZinc (Chuffed/Gecode) solution file
├── show-gist.py              # Visualizes a Gist search-tree node from grid.txt
├── solve.sh                  # Convenience script to run Gecode with example.dzn and plot output
├── benchmarks-results/       # Raw solver outputs from benchmark runs
├── web/                      # Dockerized Flask web app for visualizing solutions in the browser
├── specification.md          # Original problem statement
├── Final_Report.pdf          # Full project report with analysis and result tables
└── helpful_links.md          # MiniZinc documentation and packing references
```

---

## Key Modeling Ideas

The main model ([`2dpacking_intervals.mzn`](2dpacking_intervals.mzn)) improves dramatically over the baseline ([`simple_model.mzn`](simple_model.mzn)) through four techniques:

1. **Global Non-Overlap Constraint**: Uses MiniZinc's `diffn_k` global constraint over box positions and sizes, with an area-based upper bound $n = \lfloor k^2 / (x \cdot y) \rfloor$.
2. **Symmetry Breaking**: Pins the first box to the origin `(1, 1)` in horizontal orientation and applies `lex2(positions)` to remove equivalent box permutations.
3. **GCD Domain Reduction**: Restricts box coordinates to multiples of $\gcd(x, y)$ (offset by 1 for 1-based indexing). By Bézout's identity, dense packings—including "donut" patterns—preserve this grid structure, cutting translation symmetries and reducing solve times by orders of magnitude.
4. **Search Strategy & Solver**: Uses a custom `seq_search` (branching on `positions` with `input_order` / `indomain_min`, then `sizes` with `input_order` / `indomain_max`) paired with the **Chuffed** lazy clause generation solver.

With these optimizations, the model solves all benchmark instances up to $k = 69$ and all instances for box sizes $15 \times 20$ and $20 \times 25$ within the 5-minute timeout (see [`Final_Report.pdf`](Final_Report.pdf) for complete tables and plots).

---

## Prerequisites

- **[MiniZinc](https://www.minizinc.org/)** (includes the `chuffed` and `gecode` solvers).
- **Python 3** with `matplotlib` and `numpy` (only needed for the plotting scripts):
  ```bash
  pip install matplotlib numpy
  ```
- **Docker & Docker Compose** (optional, only needed for the web visualizer).

### macOS PATH Setup

If you installed the MiniZinc IDE on macOS, add its CLI binaries to your `PATH`:

```bash
export PATH="/Applications/MiniZincIDE.app/Contents/Resources:$PATH"
```

---

## Quick Start

### 1. Solve a Single Instance

Run the main model directly from the command line by passing `k`, `x`, and `y`:

```bash
minizinc --solver chuffed 2dpacking_intervals.mzn \
  --cmdline-data "k = 59" --cmdline-data "x = 15" --cmdline-data "y = 20" \
  --output-time
```

Redirect the output to a file (e.g., `> solution.txt`) if you want to visualize it with `plot.py`.

### 2. Run the Benchmark Suite

[`run_bench.py`](run_bench.py) runs the 36 benchmark instances defined in [`specification.md`](specification.md) ($x \in \{5, 10, 15, 20\}$, $y = x + 5$, $k \in \{19, 29, \dots, 99\}$):

```bash
python3 run_bench.py 2dpacking_intervals.mzn
```

Available options:

| Option | Description | Default |
| :--- | :--- | :--- |
| `-s`, `--solver` | MiniZinc solver to use (`chuffed`, `gecode`, ...) | `chuffed` |
| `-t`, `--time-limit` | Time limit per instance in milliseconds | `300000` (5 min) |
| `-d`, `--out-dir` | Output directory for benchmark result files | `./benchmarks-results` |

Example with custom solver and 60-second timeout:

```bash
python3 run_bench.py 2dpacking_intervals.mzn --solver gecode --time-limit 60000
```

---

## Visualization

### Plot a Single Solution (`plot.py`)

Render any MiniZinc (`chuffed`/`gecode`) solution file—for example, one of the pre-computed results in `benchmarks-results/`:

```bash
python3 plot.py benchmarks-results/bench19-5.txt
```

### Plot a Gist Node (`show-gist.py`)

To inspect a node from Gecode's Gist search tree, save the node output into a file named `grid.txt` in the repository root and run:

```bash
python3 show-gist.py <k> <x> <y>
```

### Plot Benchmark Execution Times (`benchplot.py`)

Plot execution time as a function of pallet size $k$ across all `bench*.txt` files in a directory:

```bash
python3 benchplot.py benchmarks-results
```

### Web Visualizer (`web/`)

A Dockerized Flask web app is included in [`web/`](web/) to visualize both MiniZinc and Gist outputs directly in the browser:

```bash
cd web
docker compose up --build
```

Then open [http://localhost:7777](http://localhost:7777), paste the solver output (including `x:`, `y:`, `k:` parameters), and generate the plot.

---

## Authors

- **Andrea Ciccarello**
- **Gian Marco Simonazzi**

*Constraint Programming Course — University of Parma*
