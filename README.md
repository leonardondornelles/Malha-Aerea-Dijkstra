# Air Network - Time-Dependent Route Optimization

<p align="center">
  <img src="https://img.shields.io/badge/Java-17+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Algorithm-Time--Dependent%20Dijkstra-007ACC?style=for-the-badge" alt="Algorithm">
  <img src="https://img.shields.io/badge/Data-ANAC-success?style=for-the-badge" alt="ANAC">
</p>

---

## Overview

This project implements a Java application for computing optimal flight itineraries over the Brazilian air transportation network using a **Time-Dependent Dijkstra** algorithm.

Unlike the classical shortest-path problem, flight connections are constrained by departure schedules, arrival times, and mandatory ground connection intervals. The algorithm models these temporal constraints while preserving the efficiency of Dijkstra's algorithm through the use of adjacency lists and a priority queue.

The application operates on real-world flight data provided by **ANAC (Agência Nacional de Aviação Civil)** and supports both standard route computation and contingency scenarios involving airport closures.

---

## Problem Description

The Brazilian air transportation network is represented as a directed graph in which:

* Vertices correspond to airports.
* Edges correspond to scheduled flights.
* Edge traversal depends on temporal feasibility rather than solely on graph connectivity.

A flight is considered available only if:

* the passenger has already arrived at the airport;
* the required minimum connection time has elapsed;
* the scheduled departure time has not yet passed.

This transforms the problem into a **time-dependent shortest-path** problem rather than a traditional graph search.

---

## Algorithm

The routing engine is based on Dijkstra's algorithm extended to operate on a time-dependent graph.

The implementation incorporates the following constraints:

* Minimum connection time of **45 minutes** for standard airports.
* Minimum connection time of **60 minutes** for the five busiest hubs, identified dynamically through vertex degree analysis.
* Automatic handling of overnight flights using the Java `java.time` API.
* Dynamic exclusion of airports for contingency simulations.

The graph is represented using adjacency lists, enabling efficient traversal of large transportation networks.

---

## Results

### Interactive Route Map

Auxiliary Python scripts generate interactive maps using **Folium** and **OpenStreetMap**.

The example below illustrates a contingency scenario in which São Paulo (SBGR) is unavailable, requiring the algorithm to compute an alternative itinerary.

<p align="center">
    <img src="map.png" width="850">
</p>

---

### Terminal Output

For every computed itinerary, the application generates a detailed report including:

* airline
* flight number
* aircraft model
* departure and arrival times
* waiting time between flights
* total travel time

<p align="center">
    <img src="terminal.png" width="850">
</p>

---

### Complexity Analysis

The proposed implementation preserves the asymptotic efficiency of Dijkstra's algorithm while incorporating temporal constraints into edge traversal.

<p align="center">
    <img src="complexity_analysis.png" width="750">
</p>

*The figure presents a theoretical comparison of asymptotic complexities (Big-O notation) rather than empirical execution times.*

---

## Technology Stack

| Component            | Technology                                      |
| -------------------- | ----------------------------------------------- |
| Programming Language | Java 17                                         |
| Algorithm            | Time-Dependent Dijkstra                         |
| Data Structures      | Directed Graph, Adjacency Lists, Priority Queue |
| Data Processing      | BufferedReader, CSV                             |
| Date and Time        | Java Time API                                   |
| Visualization        | Python, Folium, OpenStreetMap                   |

---

## Project Structure

```text
src/
├── Main.java
├── auxiliares/
│   ├── Dijkstra.java
│   └── LeitorCSV.java
├── model/
│   ├── Airport.java
│   ├── Flight.java
│   ├── Graph.java
│   └── ...
└── T2_Dados/
    └── ANAC flight datasets
```

---

## Running the Project

### Requirements

* Java JDK 17 or newer
* Python 3.x (optional, for map generation)

### Clone the repository

```bash
git clone https://github.com/your-username/air-network.git
```

### Compile

```bash
javac -d out src/**/*.java
```

### Execute

```bash
java -cp out Main
```

The application requests:

* Origin airport (ICAO code)
* Destination airport (ICAO code)
* Departure time

Example:

```text
Origin: SBPA
Destination: SBGR
Departure: 08:30
```

---

## Performance

Let (V) denote the number of airports and (E) the number of flights.

The algorithm executes in

**O((V + E) log V)**

using an adjacency-list representation combined with a priority queue.

This complexity makes the implementation suitable for dense flight networks containing thousands of scheduled flights while remaining significantly more scalable than matrix-based shortest-path approaches.

---

## Academic Context

This project was developed for the **Data Structures and Algorithms** course at **PUCRS**.

Its objective is to demonstrate the application of graph theory and shortest-path algorithms to a realistic transportation optimization problem using authentic flight data from the Brazilian civil aviation network.

---

## Authors

**Leonardo Dornelles**

**Eduardo Auler**

Pontifical Catholic University of Rio Grande do Sul (PUCRS)
