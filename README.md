# WorldQuant Brain Alpha Automation Toolkit

This repository provides a structured automation framework for alpha research and submission on the WorldQuant Brain platform. It streamlines the full workflow from alpha generation to submission, improving research efficiency and scalability.

## Core Functionality

### 1. Alpha Generation and Simulation

- Generates alpha expressions using predefined alpha templates.
- Searches WorldQuant datafields based on customizable search conditions.
- Automatically submits simulations to the WorldQuant Brain backend.
- Detects session timeouts and performs automatic re-login to ensure uninterrupted execution.

### 2. Result Filtering and Variation Testing

- Filters simulation results according to configurable performance criteria.
- Extracts promising alpha expressions from qualified results.
- Systematically generates variations by modifying simulation settings or operators.
- Re-runs simulations to evaluate robustness and performance improvements.

### 3. Automated Submission and Documentation

- Scans filtered results to identify alphas that meet submission standards.
- Automatically submits eligible alphas to the platform.
- Organizes submitted alphas into structured Markdown documentation for tracking, review, and portfolio management.

## Objective

To build a scalable, reproducible, and automated alpha research pipeline that reduces manual intervention and increases research efficiency on the WorldQuant Brain platform.

## Note

This toolkit was originally written for personal use. Personal settings and account credentials have been removed from the code, so review the configuration and supply your own credentials (for example through the `WQB_USERNAME` and `WQB_PASSWORD` environment variables) before running it.
