# HPC Cluster Benchmarking Setup (Phoronix Test Suite & OpenBenchmarking)

This guide covers installing and configuring **Phoronix Test Suite** (`v10.8.6`) with **OpenBenchmarking.org** integration on Ubuntu Linux for interactive, automated batch, and stress-test benchmarking of HPC cluster nodes (`pts/hpl`, `pts/hpcc`, `pts/hpcg`, `pts/stream`).

- **PHP 8.1 CLI Runtime**: Configured with `allow_url_fopen`, `file_uploads`, and `allow_url_include` enabled to support OpenBenchmarking.org authentication and remote test profile downloads.
- **Execution Modes**: Supports interactive exploration, unattended **Batch Mode** for automated HPC cluster runs, and multi-workload **Stress-Run Mode** for sustained thermal and stability testing.

---

## Step 1: Install & Configure PHP Prerequisites

Install PHP 8.1 and the required extensions:

```bash
sudo apt update
sudo apt install -y php8.1 php8.1-cli php-xml php-zip php-gd php-curl
```

Edit the PHP CLI configuration to enable the directives required for OpenBenchmarking.org login and test downloads:

```bash
sudo vim /etc/php/8.1/cli/php.ini
```

Locate and set the following options (search with `/allow_url_fopen`):

```ini
allow_url_fopen = On
file_uploads = On
allow_url_include = On
```

Save and exit (`:wq`).

---

## Step 2: Clone & Install Phoronix Test Suite

Clone the official repository:

```bash
git clone https://github.com/phoronix-test-suite/phoronix-test-suite.git
cd phoronix-test-suite
```

Choose one of the two installation methods below:

### Option A: System-Wide Installation (as Root)

```bash
sudo bash install-sh
```

### Option B: Local User Installation (Non-Root / Custom Directory)

```bash
bash install-sh ~/pts
```

Verify the installed version:

```bash
phoronix-test-suite version
```

---

## Step 3: Link Your OpenBenchmarking.org Account

Register a free account at `https://openbenchmarking.org/` and verify your email, then authenticate from the CLI:

```bash
phoronix-test-suite openbenchmarking-login
```

Expected prompt flow:

```text
OpenBenchmarking.org User-Name: <your-username>
OpenBenchmarking.org Password:
The Account Has Been Setup.
```

---

## Step 4: Configure Batch Mode (Unattended HPC Benchmarking)

Configure default non-interactive batch settings for automated cluster runs:

```bash
phoronix-test-suite batch-setup
```

Recommended responses for autonomous HPC execution:

| Prompt | Setting |
| :--- | :--- |
| Save test results when in batch mode (`Y/n`) | `y` |
| Open the web browser automatically when in batch mode (`y/N`) | `n` |
| Auto upload the results to OpenBenchmarking.org (`Y/n`) | `y` |
| Prompt for test identifier (`Y/n`) | `n` |
| Prompt for test description (`Y/n`) | `n` |
| Prompt for saved results file-name (`Y/n`) | `n` |
| Run all test options (`Y/n`) | `n` |

Verify the saved batch configuration file:

```bash
cat ~/.phoronix-test-suite/user-config.xml
```

---

## Step 5: Discover & Inspect Benchmarks

List available tests, suites, and recommended profiles:

```bash
# List all available test profiles
sudo phoronix-test-suite list-available-tests

# List all available test suites
sudo phoronix-test-suite list-available-suites

# List recommended OpenBenchmarking.org test profiles
sudo phoronix-test-suite list-recommended-tests
```

Search for HPC-specific benchmarks (such as HPL / HPCC):

```bash
sudo phoronix-test-suite search hpl
```

Sample output:

```text
TEST PROFILES
pts/hpcc-1.2.8   HPC Challenge                      Processor
pts/hpl-1.0.0    HPL Linpack                        Processor

TEST SUITES
pts/hpc-1.1.13   HPC - High Performance Computing   System
```

Inspect metadata (license, platform support, download size, and estimated runtime) for a specific test profile:

```bash
sudo phoronix-test-suite info pts/hpcc-1.2.8
```

Calculate the total estimated execution time before launching a run:

```bash
sudo phoronix-test-suite estimate-run-time pts/hpcc-1.2.8
```

Expected output:

```text
pts/hpcc-1.2.8 1 Hour, 4 Minutes, 30 Seconds

TOTAL TIME ESTIMATE: 1 Hour, 4 Minutes, 30 Seconds
```

---

## Step 6: Run Benchmarks (Three Execution Modes)

### 6.1 Interactive Mode

Launch the menu-driven interactive benchmarking interface:

```bash
sudo phoronix-test-suite interactive
```

### 6.2 Non-Interactive / Batch Mode *(Recommended for HPC Automation)*

```bash
# Install dependencies and run a benchmark automatically
sudo phoronix-test-suite batch-benchmark pts/apache-3.0.0

# Example: Run HPL Linpack in batch mode
sudo phoronix-test-suite batch-benchmark pts/hpl

# Install test dependencies only (single or multiple HPC benchmarks)
sudo phoronix-test-suite batch-install pts/apache-3.0.0
sudo phoronix-test-suite batch-install pts/hpl pts/hpcg pts/stream

# Run an already-installed benchmark directly (checks dependencies first)
sudo phoronix-test-suite batch-run pts/apache-3.0.0
```

> **Note:** If you run benchmarks with `sudo`, also run `sudo phoronix-test-suite batch-setup` so root's batch configuration matches your user settings.

### 6.3 Stress-Run Mode *(Multi-Workload Stability & Thermal Testing)*

Run multiple HPC workloads continuously under load:

```bash
sudo phoronix-test-suite stress-run pts/hpl pts/hpcg pts/stream
```

Optional environment variables for `stress-run`:

| Variable | Description |
| :--- | :--- |
| `PTS_CONCURRENT_TEST_RUNS` | Number of tests to execute concurrently during the stress run |
| `TOTAL_LOOP_TIME` | Total duration (in minutes) to loop the stress-run workload |
| `TEST_RESULTS_NAME` | Result file name used to save the hardware sensor summary |

Example with environment variables:

```bash
sudo PTS_CONCURRENT_TEST_RUNS=2 TOTAL_LOOP_TIME=30 TEST_RESULTS_NAME=hpc-stress-01 \
  phoronix-test-suite stress-run pts/hpl pts/hpcg pts/stream
```

---

## Step 7: View Saved Benchmark Results

List saved test results for your user account:

```bash
ls ~/.phoronix-test-suite/test-results/
```

*(If benchmarks were executed with `sudo`, results are saved under `/var/lib/phoronix-test-suite/test-results/` or `/root/.phoronix-test-suite/test-results/`.)*
