# Introduction to Git and GitHub

## Project Overview

This repository is a Git/GitHub learning exercise containing simple- and compound-interest command-line
calculators.

## Features and Flow

- `simple-interest.sh` prompts for principal, annual rate, and years, then computes simple interest as
  `principal × rate × years / 100`.
- `compound_interest.py` prompts for the same values and computes the final amount using
  `principal × (1 + rate / 100) ** years`.

## Technology Stack

- Bash and Python 3.
- The simple-interest script uses the `expr` command; no third-party Python packages are imported.
- No dependency manifest or pinned runtime versions are included.

## Repository Structure

- `simple-interest.sh`: simple-interest shell calculator.
- `compound_interest.py`: compound-interest Python calculator.
- `LICENSE`, `CONTRIBUTING.md`, and `CODE_OF_CONDUCT.md`: repository guidance.

## Setup and Run

Install Bash, Python 3, and the system `expr` utility. Run either program from the repository root:

```sh
bash simple-interest.sh
python3 compound_interest.py
```

Both programs prompt for their inputs. No automated test suite is included.

## Architecture and Integrations

The scripts read values interactively from standard input and print results to standard output. They do not
share state, call external APIs, or persist results.

## Roadmap and Known Limitations

- These are educational command-line examples and do not validate financial inputs beyond the shell/Python
  conversion performed by each program.
- No TODO/FIXME markers or automated tests were found.

## Verification Required

The former README included a generic `© 2022 XYZ, Inc.` attribution that cannot be verified from the tracked
source; the source comments instead attribute the sample scripts to IBM/Upkar Lidder. Confirm the intended
copyright/attribution before publishing.
