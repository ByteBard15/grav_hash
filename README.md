# Orbit-Hash: Chaotic Three-Body Hashing

## 🌌 Project Overview

**Orbit-Hash** is a Proof of Concept (POC) that explores the intersection of celestial mechanics and cryptography. It implements a non-standard hashing algorithm where the "digest" is derived from the final state of a simulated **Three-Body Problem**.

By mapping input data to the initial conditions of three point masses in a gravitational system, this project leverages the inherent **chaos** of N-body simulations to produce a deterministic, one-way hash.

---

## 🌪️ The Concept: Chaos as a Cipher

The Three-Body Problem is famously unpredictable. Unlike a two-body system (like the Earth and the Moon), a three-body system has no general closed-form solution and is extremely sensitive to initial conditions.

### How it works:

1. **Input Mapping:** The input message (string or buffer) is partitioned and mapped to the initial positions ($x, y, z$) and velocities ($v_x, v_y, v_z$) of three virtual masses.
2. **The Simulation:** A high-precision C++ engine runs a gravitational simulation for a fixed number of "time steps."
3. **The Result:** Even if two inputs differ by a single bit, the resulting gravitational interactions cause the bodies to fly off in completely different directions.
4. **The Digest:** The final coordinates of the bodies are sampled, normalized, and converted into a hexadecimal hash string.

### The Physics

The simulation calculates the force between each pair of bodies using Newton’s Law of Universal Gravitation:

$$F = G \frac{m_1 m_2}{r^2}$$

To ensure the hash is deterministic, the project uses a fixed-step **Runge-Kutta (RK4)** integrator, ensuring that the same input always yields the same final "orbital" state.

---

## 🏗️ Architecture

### 🔴 The C++ Physics Engine

* **Integrator:** A 4th-order Runge-Kutta solver for high-precision motion tracking.
* **Chaos Controller:** Manages the "Time-to-Live" for the simulation to ensure the hash is generated in a reasonable timeframe.
* **Precision Management:** Uses `double` or `long double` precision to maximize the sensitivity of the hash.

### 🟢 The Node.js Addon (N-API)

* **Bridge:** Exposes the simulation to JavaScript, allowing users to `hash('hello world')` as if it were a standard library.
* **Vector Marshalling:** Translates JavaScript objects into C++ structs representing mass and velocity.

---

## 📊 Comparison: Classic vs. Orbit

| Feature | Standard SHA-256 | Orbit-Hash (POC) |
| --- | --- | --- |
| **Mechanism** | Bitwise Logical Ops (XOR/SHR) | Differential Equations |
| **Foundation** | Computer Science / Discrete Math | Classical Mechanics / Chaos Theory |
| **Sensitivity** | High (Avalanche Effect) | Extreme (Sensitive Dependence) |
| **CPU Usage** | Optimized/Low | High (Simulation Intensive) |

---

## 🛠️ Key Components

* **Initial State Generator:** Converts data chunks into mass and coordinate values.
* **The Integrator:** The mathematical heart that "evolves" the system over time.
* **Finalizer:** Collapses the 3D coordinates into a fixed-length bitstream.

---

> [!IMPORTANT]
> **Scientific Note:** This is a **Deterministic Chaos** implementation. While it mimics the properties of a cryptographic hash, it is primarily an exploration of how physical systems can be used for data transformation. It is not intended for production-grade security.

---

## 🚀 Future Exploration

* **N-Body Scaling:** Expanding the simulation to 4, 8, or 16 bodies for increased complexity.
* **Relativistic Effects:** Incorporating Einsteinian gravity to see if time dilation affects hash collision rates.
* **GPU Acceleration:** Offloading the simulation to CUDA to handle massive input buffers.