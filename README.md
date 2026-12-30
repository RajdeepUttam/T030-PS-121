# ✈️ T030-PS-121: Airport Ground Handling Slot & Gate Allocation Engine

![Python Version](https://img.shields.io/badge/Python-3.10%2B-blue)
![Tests](https://img.shields.io/badge/Tests-Pytest-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 📖 Project Overview
This project is a comprehensive, command-line driven simulation of an **Airport Operations Control Centre**. Built as a Capstone Project for PS-121, it automates the complex logistical challenges of airport ground handling, including:

*   **Runway Management:** Allocating arrival and departure slots within 15-minute runway capacity bins, prioritizing delayed departures.
*   **Gate & Stand Allocation:** Assigning contact gates and remote stands based on aircraft size, airline contracts, and pier restrictions (Domestic vs. International).
*   **Adjacency Blocking:** Preventing Code E aircraft from occupying adjacent gates simultaneously to ensure safety clearances.
*   **Turnaround Task Scheduling:** Managing ground service teams (Deboarding, Cleaning, Fuelling, Catering, Boarding) using a dependency graph and earliest-availability logic.
*   **Financial Billing:** Calculating parking fees, aerobridge charges, towing costs, and delay penalties.

## 🚀 Quick Start

### 1. Prerequisites
Ensure you have Python 3.10 or higher installed on your machine.

### 2. Running the Engine
Navigate to the root directory of the project and execute the main pipeline:

    python src/main.py

### 3. Expected Outputs
Upon successful execution, the engine processes the master data and `commands.txt`, and generates four output files in the root directory:
*   📄 `gate_plan.csv` - Stand occupancy intervals, modes, and assignment reasons.
*   📄 `slot_bins.csv` - Runway utilization and pushed movements per 15-minute bin.
*   📄 `task_schedule.csv` - Ground service task timelines, assigned teams, and delays.
*   📄 `charges.csv` - Itemized billing statements and totals per airline.

## 🎥 Demo Video
[Watch the 5-minute Demo Video](https://drive.google.com/file/d/1TimwS-EPDAEB0paskJhWF4Glx3INgQ6Y/view?usp=sharing)

## 🧪 Testing
The project includes a test suite that verifies edge cases and business rules (e.g., runway overflow priority and domestic gate restrictions).

To run the tests, install `pytest` and execute:

    pip install pytest
    python -m pytest tests/

## 📂 Repository Structure

    T030-PS-121/
    │
    ├── data/                  # Airport master CSV files and operational commands
    ├── src/                   # Main application source code
    │   ├── main.py            # Core integration and execution entry point
    │   ├── parser.py          # CSV ingestion and data cleaning
    │   ├── runway.py          # 15-minute bin allocation and overflow logic
    │   ├── gate_manager.py    # Stand assignment, buffers, and adjacency blocking
    │   ├── task_scheduler.py  # Parallel task scheduling and team assignment
    │   ├── charges.py         # Financial calculations (Parking, Tow, Aerobridge)
    │   └── outputs.py         # CSV export functions
    │
    ├── tests/                 # Pytest suite
    │   └── test_rules.py      # Edge case assertions
    │
    ├── DESIGN.md              # System architecture and business rule register
    ├── DECISION_LOG.md        # Development trade-offs and decisions
    └── README.md              # Project documentation

## 🧠 Key Business Rules Implemented
*   **BR-01:** Runway capacity (12 movements per bin) with delayed departure priority.
*   **BR-03:** Gate compatibility (size code, pier mode, and adjacency blocking).
*   **BR-05:** 15-minute buffer between consecutive aircraft on the same gate.
*   **BR-06:** Parallel ground service task scheduling with team availability tracking.
*   **BR-09:** Real-time charge calculation based on actualized occupancy times.

---
*Developed by **Rahul Y** and **Rajdeep Uttam** for Team T030, CSDS B.*
