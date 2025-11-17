---
title: "Alarm Clock & Traffic Light Controller — Digital Logic Design"
description: "Full digital clock system with day tracking and a 20-state traffic light FSM built using SystemVerilog."
pubDate: 2024-06-05
heroImage: '/src/assets/blog-placeholder-2.jpg'

tags: ["SystemVerilog", "Digital Logic", "FSM", "Hardware Design"]
---


## Overview
This project includes two hardware designs:

### 1. A digital **alarm clock** system  
with:
- Seconds, minutes, hours counters  
- Day-of-week tracking  
- Configurable alarm  
- Custom date_counter module  
- 7-segment display outputs  

### 2. A **20-state traffic light controller**  
used to manage independent left-turn and straight-flow lanes.

---

## Concepts Practiced
- Finite State Machines (FSM)  
- Clock division  
- Combinational vs sequential logic  
- Hardware modularity  
- Testbench creation  
- Simulation and waveform analysis  

---

## Design Highlights

### Alarm Clock
- Variable-length date counter  
- Cleanly separated modules  
- Parameterized counters  
- Debouncing for user inputs  

### Traffic Light Controller
- 20 unique states  
- Timers for green/yellow  
- Sensor-based transitions  
- Fully simulated behavior  

---

## Challenges
The testbench debugging was the most time-consuming part — making sure the next-state logic matched the state diagram exactly.

