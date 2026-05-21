# 📊 StockFlow (SmartInventory System)

<div align="center">
  
  <p align="center">
    <strong>Bridging high-frequency transaction algorithms with real-time supply chain safety nets.</strong>
  </p>

  [![C++ Standard](https://img.shields.io/badge/C%2B%2B-17-blue.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://en.cppreference.com/w/cpp/17)
  [![Framework](https://img.shields.io/badge/Backend-Crow-E01E5A.svg?style=for-the-badge&logo=slack&logoColor=white)](https://github.com/CrowCpp/Crow)
  [![Build System](https://img.shields.io/badge/Build-CMake-064F8C.svg?style=for-the-badge&logo=cmake&logoColor=white)](https://cmake.org/)
  [![Dependency Manager](https://img.shields.io/badge/vcpkg-Library_Manager-5C2D91.svg?style=for-the-badge&logo=microsoft&logoColor=white)](https://github.com/microsoft/vcpkg)
  [![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
  
</div>

---

## 📖 The Story: Why StockFlow?

### ⚠️ The Problem
In modern supply chain logistics, a **1-day delay** cascades into weeks of backlogged operations. Traditional Enterprise Resource Planning (ERP) software is static—it records what has *already happened* but fails to forecast stock depletion or handle dynamic re-routing in real time. Operations managers are forced to wait for daily reports, leading to two costly failures:
* **Stock-outs**: Empty shelves during high-demand windows.
* **Dead Stock**: Millions of dollars in capital tied up in slow-moving items.

### 💡 The StockFlow Solution
**StockFlow** is an active supply chain simulator and real-time risk engine. It models the flow of time and logistics as a series of deterministic events. By integrating memory-efficient Data Structures & Algorithms (DSA) directly into the core execution pipeline, StockFlow acts as an in-memory transactional database. It predicts demand trends, highlights supplier bottlenecks, and lets operators run **"what-if" simulations**—allowing them to step forward in time to test purchasing options, and roll back time (time-travel) if a decision leads to deficit or budget overflow.

---

## 🗺️ System Architecture

StockFlow uses a modular decoupling architecture separating the high-speed data engine from the web presentation layers:

```mermaid
graph TD
    %% Define styles
    classDef client fill:#eef2f3,stroke:#7f8c8d,stroke-width:2px,color:#2c3e50;
    classDef server fill:#d5f5e3,stroke:#27ae60,stroke-width:2px,color:#196f3d;
    classDef ds fill:#ebdef0,stroke:#8e44ad,stroke-width:2px,color:#4a235a;
    classDef storage fill:#fcf3cf,stroke:#f39c12,stroke-width:2px,color:#7e5109;

    subgraph Client ["Client (Frontend Presentation Layer)"]
        UI["💻 Web Interface (HTML5 / CSS3 / Vanilla JS)"]
        Dashboard["📊 Command Center Dashboard"]
        Inventory["📦 Inventory Table Catalog"]
        Analytics["📈 Logistics Analytics Charts"]
    end
    
    subgraph Server ["Server (Crow C++ Backend Layer)"]
        API["📡 HTTP Router / REST API Endpoints"]
        Controller["⚙️ System Simulation Controller"]
    end

    subgraph Engine ["DSA Core Engine (In-Memory Models)"]
        HashMap["🔑 std::unordered_map <br> O(1) SKU Index Database"]
        PriorityQueue["⚠️ std::priority_queue <br> Risk alerts / Heap sorting"]
        Queue["🚚 std::queue <br> FIFO Shipments Conveyor Belt"]
        Stack["⏱️ std::stack <br> LIFO System State Snapshot Undo"]
        SlidingWindow["📈 Sliding Window <br> Demand Trend Forecasting"]
    end

    subgraph Database ["Data Store (File System)"]
        CSVs["📁 data/*.csv files <br> (Initial CSV load parameters)"]
    end

    %% Connections
    UI -->|Fetch API Requests| API
    API -->|JSON State Payloads| UI
    API --> Controller
    Controller --> HashMap
    Controller --> PriorityQueue
    Controller --> Queue
    Controller --> Stack
    Controller --> SlidingWindow
    
    Controller -.->|Initialize Startup Data| CSVs

    %% Apply Styles
    class UI,Dashboard,Inventory,Analytics client;
    class API,Controller server;
    class HashMap,PriorityQueue,Queue,Stack,SlidingWindow ds;
    class CSVs storage;
```

---

## 🧱 Data Structures & Complexity Matrix

Below is the design breakdown of why each specific data structure was chosen for the simulator engine:

| Character in Story | Data Structure | Operation | Complexity | Startup Justification |
| :--- | :--- | :--- | :--- | :--- |
| **The Catalog Index** | Hash Map (`std::unordered_map`) | `find(sku)` / `insert()` | **$O(1)$ average** | Fast, constant-time indexing of products. Prevents linear search lags when scaling to millions of SKUs. |
| **The Risk Sentinel** | Priority Queue (`std::priority_queue`) | `top()` / `pop()` | **$O(1)$ read / $O(\log N)$ write** | A max-heap configured to prioritize items by an active Risk Score (combination of depleted stock + velocity). Evaluates critical items first. |
| **The Conveyor Belt** | Queue (`std::queue`) | `push()` / `pop()` | **$O(1)$ push & pop** | Models the physical, sequential transit pipeline of incoming trucks. First-In, First-Out (FIFO) ensures realistic delivery delays. |
| **The Time Machine** | Stack (`std::stack`) | `push(state)` / `pop()` | **$O(1)$ snapshot storage** | Logs complete system snapshots. Underpins the transactional LIFO undo mechanism to revert the state of the entire simulation. |
| **The Trend Forecaster** | Sliding Window (Array / Vector) | `calculateMovingAverage()` | **$O(K)$ time ($K$-day range)** | Tracks moving averages of sales over a set window of days to forecast dynamic restock margins without parsing millions of archival logs. |

---

## ✨ Features

* **📊 Command Center (Risk Dashboard)**: Real-time system status indicators, low/critical threshold monitoring, and a high-priority risk list sorted dynamically by urgency.
* **📦 Warehouse Catalog (SKU Tracking)**: Clean grid interface displaying stock quantities, category logs, unit velocities, and icons. 
* **📈 Supply Chain Analytics**: Models transit pipelines. Renders graphical metrics for daily historical sales and active delivery conveyor belts.
* **⚙️ Dynamic Configuration Controls**: Recalibrate system safety margins on-the-fly. Adjust low-stock boundaries and demand forecasting windows.
* **⏱️ Time Simulation Loop**: Simulates time flow (advancing days) where customer orders deplete inventory, risk engines re-evaluate items, and incoming shipments arrive.

---

## 🛠️ Tech Stack

* **Language**: C++17 (for raw performance, resource constraints, and compiler-level optimizations).
* **Backend Router**: [Crow C++ Framework](https://crowcpp.org/) (High-performance header-only C++ routing server).
* **Front-end Render**: Mustache Templates (compiled HTML injection).
* **Branding Layer**: Custom responsive Vanilla CSS, Modern Google Fonts, and Google Material Icons.
* **Build System**: CMake (>= 3.10)
* **Package Manager**: Microsoft `vcpkg` (handles automated dependency fetching).

---

## 📸 Interface Preview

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
├── assets/                 # Branding and system screenshots
│   ├── Dashboard.png
│   ├── Inventory.png
│   ├── Analysis1.png
│   ├── Analysis2.png
│   └── Settings.png
├── data/                   # System databases (CSV storage format)
│   ├── alerts.csv          # Pre-configured warehouse warnings
│   ├── daily_sales.csv     # Sales metrics for demand forecasting
│   ├── dashboard_stats.csv # Core KPI values
│   ├── inventory.csv       # SKU database
│   ├── settings.cfg        # Persistent system thresholds (created locally)
│   ├── shipments.csv       # Queued supply chain logistics
│   └── transactions.csv    # Historic warehouse logs
├── docs/                   # Academic reports & analysis
│   ├── SRS_Analysis_Report.md
│   └── srs.txt
├── src/                    # Backend engine code
│   └── main.cpp            # Crow server, CSV loaders, & memory engine
├── templates/              # Presentation views (Mustache templates)
│   ├── analysis.html       # Supply chains analytics dashboard
│   ├── index.html          # Core dashboard Command Center
│   ├── inventory.html      # SKU catalog table
│   └── settings.html       # Alert parameter config view
├── .gitignore              # Git ignore configurations
├── CMakeLists.txt          # CMake project build guidelines
└── README.md               # Visual documentation (this file)
```

---

## ⚙️ Build & Run Instructions

### 1. Prerequisites
Ensure you have the following installed on your machine:
* C++17 compliant compiler (MSVC, GCC >= 8, or Clang >= 7)
* [CMake](https://cmake.org/download/) (Version 3.10 or higher)
* [vcpkg](https://github.com/microsoft/vcpkg) (Microsoft C++ Library Manager)

### 2. Dependency Setup
Install the **Crow C++ framework** library using `vcpkg`:
```bash
# Execute package manager installation
vcpkg install crow
```

### 3. Build & Configuration
1. Open a terminal in the project root directory.
2. Generate the CMake build configuration using your `vcpkg` toolchain file (replace `[vcpkg-root]` with the actual installation directory of vcpkg on your system):

```bash
# Configure the build system
cmake -B build -DCMAKE_TOOLCHAIN_FILE="[vcpkg-root]/scripts/buildsystems/vcpkg.cmake"
```

### 4. Compilation
Compile the backend binaries in Release configuration:
```bash
# Compile project
cmake --build build --config Release
```

### 5. Running the Application
Spin up the local backend server:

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

To expand StockFlow into an enterprise-grade ERP/Logistics solution, the following features are on the roadmap:
* **Trie-Based Autocomplete**: Optimize prefix-matching SKU lookups in $O(L)$ time (where $L$ is search query length) instead of performing linear searches.
* **Knapsack Restock Optimizer**: Incorporate a 0/1 Knapsack dynamic programming algorithm allowing managers to submit a budget value, instantly calculating the most valuable restock purchase bundle.
* **Sliding Window Linear Regression**: Shift forecasting from simple moving averages to linear regression equations over daily sales vectors to predict seasonality.
