# 📊 StockFlow (SmartInventory System)

[![C++ Standard](https://img.shields.io/badge/C%2B%2B-17-blue.svg?style=flat&logo=c%2B%2B)](https://en.cppreference.com/w/cpp/17)
[![Framework](https://img.shields.io/badge/Backend-Crow-red.svg?style=flat)](https://github.com/CrowCpp/Crow)
[![Build System](https://img.shields.io/badge/Build-CMake-orange.svg?style=flat&logo=cmake)](https://cmake.org/)
[![Dependency Manager](https://img.shields.io/badge/Dependencies-vcpkg-purple.svg?style=flat)](https://github.com/microsoft/vcpkg)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

**StockFlow (SmartInventory System)** is a high-performance Data Structures & Algorithms (DSA)-based supply chain risk management and inventory simulation system. Built with C++17 and the Crow micro-framework, it features a responsive HTML/JS dashboard that models real-world logistical workflows. 

Unlike traditional inventory recorders, StockFlow incorporates time-based simulation engines, algorithmic risk analysis, and state rollbacks to demonstrate practical applications of fundamental computer science concepts in industrial logistics.

---

## 🚀 Key Modules & Design

1. **Real-time Analytics & Dashboard**: Monitors live supply chain flow, tracking low/critical stock counts and moving average demand forecasting.
2. **Inventory Management**: Implements structured SKU tracking, categorizations, daily velocity logs, and live status classifications.
3. **Supply Chain Simulation**: Simulates the flow of time (days passing) and models incoming shipments moving along the logistics pipeline.
4. **Risk Scoring Engine**: Automatically ranks inventory item vulnerability based on demand velocity and stock depletion levels.
5. **State rollback (Time Travel)**: Uses a transactional memory system to undo simulation days and restore exact historical database states.

---

## 🧱 Core Data Structures & Algorithm Mappings

StockFlow is structured around explicit Data Structures and Algorithms to optimize performance and simulate realistic data flows:

| Data Structure / Algorithm | System Feature | Operation | Complexity | Justification |
| :--- | :--- | :--- | :--- | :--- |
| **Hash Map** (`std::unordered_map`) | Inventory Database | SKU Lookup / Update | $O(1)$ average | Enables constant-time lookups and modifications of thousands of individual products by their SKU ID. |
| **Priority Queue** (`std::priority_queue`) | Risk Dashboard Alerts | Alert Ranking | $O(\log N)$ push / $O(1)$ top | Evaluates inventory safety margins and displays the Top 5 most critical items prioritized by their risk score. |
| **Queue** (`std::queue`) | Supply Chain Timeline | Shipment Logistics | $O(1)$ push/pop | Models "First-In, First-Out" (FIFO) transit flows where shipments ordered first arrive at the warehouse first. |
| **Stack** (`std::stack`) | Undo/Rollback System | State Recovery | $O(1)$ push/pop | Logs daily database snapshots to allow LIFO (Last-In, First-Out) time-travel, restoring inventory levels and queue states. |
| **Sliding Window** | Demand Forecasting | Moving Average | $O(K)$ window | Calculates moving averages over a $K$-day window of sales history to predict future demand and smooth anomalies. |

---

## ✨ Features

* **📊 Risk Dashboard**: Displays dynamic stock warnings, system health levels, and risk-ordered item lists.
* **📦 Inventory Management**: Live SKU tracking with searchable catalog details, category metrics, and custom threshold controls.
* **📈 Supply Chain Analytics**: Historical daily sales analysis charts, bottleneck alerts, and shipping queue timelines.
* **⚙️ Dynamic Configuration**: Customize low stock thresholds, critical limits, and forecasting windows in real time.
* **⏱️ Time Simulation Engine**: Auto-advancing simulation timer that updates stock counts based on random daily demand and updates in-transit shipments.

---

## 🛠️ Tech Stack

* **Core**: C++17
* **Web Framework**: [Crow C++ Framework](https://crowcpp.org/) (High-performance header-only micro-framework)
* **Templating Engine**: Mustache HTML template rendering
* **Frontend**: Vanilla HTML5, CSS3, JavaScript (Fetch API, responsive flexbox layout)
* **Build System**: CMake (>= 3.10)
* **Dependency Manager**: Microsoft `vcpkg`

---

## 📸 Screenshots

### 🏠 Dashboard
![Dashboard](assets/Dashboard.png)

### 📦 Inventory
![Inventory](assets/Inventory.png)

### 📊 Analysis (1)
![Analysis 1](assets/Analysis1.png)

### 📊 Analysis (2)
![Analysis 2](assets/Analysis2.png)

### ⚙️ Settings
![Settings](assets/Settings.png)

---

## 📂 Project Structure

```text
StockFlow/
├── assets/                 # Screenshots and visual media
│   ├── Dashboard.png
│   ├── Inventory.png
│   ├── Analysis1.png
│   ├── Analysis2.png
│   └── Settings.png
├── data/                   # Simulated databases (CSV files)
│   ├── alerts.csv          # Warning and critical alerts
│   ├── daily_sales.csv     # Sales data for demand trend analysis
│   ├── dashboard_stats.csv # Dashboard metrics
│   ├── inventory.csv       # Inventory SKU database
│   ├── settings.cfg        # Local threshold configurations (ignored by Git)
│   ├── shipments.csv       # Pending supplier shipments
│   └── transactions.csv    # Historic stock transaction records
├── docs/                   # Documentation and reports
│   ├── SRS_Analysis_Report.md
│   └── srs.txt
├── src/                    # Backend source code
│   └── main.cpp            # C++ Crow server and data structure core
├── templates/              # HTML frontend templates (Mustache engine)
│   ├── analysis.html       # Analytics dashboard
│   ├── index.html          # Main Command Center dashboard
│   ├── inventory.html      # Inventory SKU table
│   └── settings.html       # System thresholds configurations
├── .gitignore              # Files ignored by Git
├── CMakeLists.txt          # CMake project configuration
└── README.md               # Project documentation (this file)
```

---

## ⚙️ Build & Run Instructions

Follow these steps to set up, build, and execute the C++ server.

### 1. Prerequisites
Ensure you have the following installed on your system:
* A compiler supporting C++17 (MSVC, GCC >= 8, or Clang >= 7)
* [CMake](https://cmake.org/download/) (Version 3.10 or higher)
* [vcpkg](https://github.com/microsoft/vcpkg) (Microsoft C++ Library Manager)

### 2. Dependency Setup
First, install the **Crow** library via vcpkg. Run this command inside your terminal:
```bash
# Install Crow via vcpkg
vcpkg install crow
```

### 3. Build Configuration
Navigate to the root directory of the project and configure CMake using your vcpkg toolchain file. Make sure to replace `[vcpkg-root]` with the actual installation directory of vcpkg on your machine:

```bash
# Configure the project
cmake -B build -DCMAKE_TOOLCHAIN_FILE="[vcpkg-root]/scripts/buildsystems/vcpkg.cmake"
```

### 4. Compiling the Project
Build the release binary executable:

```bash
# Build binary in Release configuration
cmake --build build --config Release
```

### 5. Running the Application
Once the compilation completes successfully, run the executable to spin up the backend:

* **Windows**:
  ```powershell
  .\build\Release\main.exe
  ```
* **macOS / Linux**:
  ```bash
  ./build/main
  ```

### 6. Local Access
Open your web browser and navigate to:
* **Dashboard**: [http://localhost:8080/](http://localhost:8080/)
* **Inventory Catalog**: [http://localhost:8080/inventory](http://localhost:8080/inventory)
* **Logistics Analysis**: [http://localhost:8080/analysis](http://localhost:8080/analysis)
* **Configuration**: [http://localhost:8080/settings](http://localhost:8080/settings)

---

## 🔮 Future Improvements

To transition the project into a commercial-grade logistics suite, the following roadmap features are planned:
* **Trie-Based Search Autocomplete**: Upgrade catalog queries to use a prefix tree (Trie), achieving $O(L)$ query autocomplete where $L$ is the string prefix length.
* **Knapsack-Based Budget Optimization**: Integrate dynamic programming (0/1 Knapsack) to calculate and recommend the optimal combination of restock items to buy within budget constraints that maximizes overall inventory risk reduction.
* **Rolling Forecast Regression**: Implement sliding window linear regression models to automate demand trend analysis and proactively order shipments.
