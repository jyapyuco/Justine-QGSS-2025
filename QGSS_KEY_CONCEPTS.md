# QGSS 2025 Key Concepts Guide

**Qiskit Global Summer School 2025**
*Theme: The Past, Present and Future of Quantum Computing*

This document outlines the key concepts and learning objectives covered throughout the Qiskit Global Summer School labs.

---

## Table of Contents

- [Lab 0: Hello Quantum World!](#lab-0-hello-quantum-world)
- [Lab 1: Recreating Famous Experiments at Home!](#lab-1-recreating-famous-experiments-at-home)
- [Lab 2: Cutting Through the Noise](#lab-2-cutting-through-the-noise)
- [Lab 3: The Power of 'Good Sampling'](#lab-3-the-power-of-good-sampling)
- [Lab 4: Quantum Error Correction](#lab-4-quantum-error-correction)
- [Function Labs: Industry Applications](#function-labs-industry-applications)

---

## Lab 0: Hello Quantum World!

**Introduction to Qiskit and Quantum Computing Basics**

### Key Concepts

#### Environment & Setup
- **Qiskit Installation**: Setting up the quantum computing development environment
- **IBM Quantum Platform**: Creating and configuring IBM Cloud accounts
- **Qiskit Runtime**: Understanding the modern Qiskit execution framework

#### Quantum Circuit Basics
- **Quantum Circuit Creation**: Building your first quantum circuits
- **Quantum Gates**: Introduction to basic quantum gates
- **GHZ State**: Creating a three-qubit Greenberger-Horne-Zeilinger state
  - Maximum entanglement across three qubits
  - Foundation for quantum communication protocols

#### Qiskit Patterns
- **Optimize Step**: Circuit optimization for quantum hardware
- **Execute Step**: Running circuits on quantum simulators and real hardware
- **Workflow Best Practices**: Structuring quantum computing projects

### Learning Outcomes
- Familiarity with Qiskit and IBM Quantum ecosystem
- Ability to create and execute basic quantum circuits
- Understanding of quantum entanglement through GHZ states

---

## Lab 1: Recreating Famous Experiments at Home!

**Fundamental Quantum Phenomena and Historical Experiments**

### Key Concepts

#### Superposition
- **Quantum Superposition**: Qubits existing in multiple states simultaneously
- **Superposition vs. Classical States**: Fundamental differences from classical bits
- **Wave-Particle Duality**: The dual nature of quantum particles

#### Interference
- **Quantum Interference**: Constructive and destructive interference patterns
- **Probability Amplitudes**: How quantum amplitudes combine
- **Phase Effects**: Role of quantum phase in interference

#### Measurement
- **Measurement Effects**: How observation affects quantum states
- **Wave Function Collapse**: Transition from superposition to definite state
- **Measurement Basis**: Different ways to measure quantum states

#### Famous Experiments

##### Double-Slit Experiment
- **Classical Double-Slit**: Interference patterns with classical waves
- **Quantum Double-Slit**: Single particles showing interference
- **Which-Path Information**: How measurement destroys interference
- **Complementarity Principle**: Wave-particle complementarity

##### Schrödinger's Cat
- **Thought Experiment**: Understanding quantum superposition at macroscopic scale
- **Quantum Paradoxes**: Limitations of classical thinking
- **Decoherence**: Why we don't see macroscopic superposition

##### CHSH Game
- **Bell Inequalities**: Testing quantum vs. classical correlations
- **Quantum Entanglement**: Non-local correlations
- **Classical vs. Quantum Bounds**: Demonstrating quantum advantage

### Learning Outcomes
- Deep understanding of fundamental quantum mechanics principles
- Ability to simulate historical quantum experiments
- Insight into quantum vs. classical behavior

---

## Lab 2: Cutting Through the Noise

**Quantum Optimization and Error Mitigation**

### Key Concepts

#### Optimization Problems
- **Max-Cut Problem**: Classic graph partitioning problem
- **Combinatorial Optimization**: NP-hard problems suitable for quantum computing
- **Graph Theory**: Vertices, edges, and partitions
- **Cost Functions**: Mapping optimization to quantum observables

#### Quantum Algorithms

##### QAOA (Quantum Approximate Optimization Algorithm)
- **Variational Algorithm**: Hybrid quantum-classical approach
- **Ansatz Design**: Problem-specific quantum circuits
- **Parameter Optimization**: Classical optimization of quantum circuit parameters
- **Approximation Ratios**: Quality of quantum solutions

#### Quantum Hardware
- **Real Quantum Devices**: Running on IBM Quantum processors
- **Hardware Constraints**: Topology, connectivity, gate fidelity
- **Circuit Mapping**: Transpilation for specific hardware

#### Error Mitigation
- **Noise in Quantum Systems**: Sources of quantum errors
  - Gate errors
  - Readout errors
  - Decoherence
- **Error Mitigation Techniques**: Improving results without full error correction
  - Zero-noise extrapolation
  - Probabilistic error cancellation
  - Measurement error mitigation
- **Hardware Efficiency**: Getting better results from NISQ devices

### Learning Outcomes
- Understanding of quantum optimization algorithms
- Practical experience with real quantum hardware
- Knowledge of error mitigation strategies for near-term quantum computers

---

## Lab 3: The Power of 'Good Sampling'

**Quantum Chemistry and Molecular Simulation**

### Key Concepts

#### Quantum Chemistry Fundamentals
- **Atomic Structure**: Electrons, orbitals, and energy levels
- **Molecular Bonding**: How atoms form molecules
- **Electronic Structure**: Distribution of electrons in molecules
- **Ground State Energy**: Lowest energy configuration

#### The Schrödinger Equation
- **Time-Independent Schrödinger Equation**: Fundamental equation of quantum mechanics
- **Eigenvalue Problems**: Finding energy eigenvalues
- **Wave Functions**: Mathematical description of quantum states
- **Hamiltonian Operator**: Total energy operator for quantum systems

#### Hamiltonian Simulation
- **Molecular Hamiltonians**: Mapping chemistry problems to quantum operators
- **Qubit Mapping**: Converting fermionic systems to qubit systems
  - Jordan-Wigner transformation
  - Bravyi-Kitaev transformation
- **Basis Sets**: Mathematical representations of atomic orbitals
- **Second Quantization**: Operator formalism for many-body systems

#### Variational Quantum Eigensolver (VQE)
- **Variational Principle**: Upper bound on ground state energy
- **Ansatz Selection**: Choosing appropriate trial wave functions
  - Hardware-efficient ansatzes
  - Chemistry-inspired ansatzes (UCC, UCCSD)
- **Classical Optimization**: Minimizing expectation values
- **Measurement Strategies**: Efficiently measuring molecular observables

#### Molecular Applications
- **Diatomic Molecules**: N₂ and O₂ simulations
- **Bond Dissociation**: Studying molecular bonds at different distances
- **Potential Energy Surfaces**: Energy as a function of nuclear coordinates
- **Hamiltonian Size**: Scaling with basis sets and molecular complexity

### Learning Outcomes
- Understanding quantum chemistry principles
- Ability to simulate molecular systems using VQE
- Knowledge of Hamiltonian formulation and qubit mappings
- Practical experience with chemistry applications on quantum computers

---

## Lab 4: Quantum Error Correction

**Building Fault-Tolerant Quantum Computers**

### Key Concepts

#### Classical Error Correction Review
- **Classical Codes**: Redundancy-based error protection
- **Code Notation [n, k, d]**:
  - n: total bits
  - k: logical bits
  - d: minimum distance (error detection/correction capability)
- **Repetition Codes**: Simplest classical error-correcting codes
- **Parity Checks**: Detecting errors through redundancy

#### Quantum Error Correction Fundamentals
- **Quantum Code Notation [[n, k, d]]**: Extension to quantum domain
- **No-Cloning Theorem**: Cannot copy quantum states
- **Quantum Redundancy**: Protecting information without cloning
- **Error Types in Quantum Computing**:
  - Bit-flip errors (X errors)
  - Phase-flip errors (Z errors)
  - Combined errors (Y = iXZ)

#### Stabilizer Formalism
- **Stabilizer Codes**: Framework for quantum error correction
- **Stabilizer Generators**: Operators that define the code space
- **Pauli Group**: X, Y, Z operators and their combinations
- **Syndrome Measurement**: Detecting errors without destroying quantum information
- **Logical Qubits**: Protected quantum information

#### Quantum Error-Correcting Codes

##### 3-Qubit Bit-Flip Code
- **Simple Redundancy**: Protecting against single bit-flip errors
- **Syndrome Detection**: Using ancilla qubits to detect errors
- **Error Recovery**: Correcting detected bit-flip errors
- **Limitations**: Only protects against one error type

##### CSS Codes (Calderbank-Shor-Steane)
- **CSS Construction**: Building quantum codes from classical codes
- **Dual Classical Codes**: Using pairs of classical codes
- **Protecting Against Both X and Z Errors**: Comprehensive protection
- **Parity Check Matrices**: Hx and Hz matrices

##### [[7,1,3]] Steane Code
- **First Perfect Quantum Code**: Encodes 1 logical qubit in 7 physical qubits
- **Distance 3**: Can correct any single-qubit error
- **Transversal Gates**: Fault-tolerant gate operations
- **Practical Implementation**: Realistic code for near-term fault tolerance

#### Fault-Tolerant Quantum Computing
- **Fault Tolerance Threshold**: Error rates needed for scalable quantum computing
- **Logical Error Rates**: Exponential suppression with code distance
- **Overhead Costs**: Physical qubits required for logical qubits
- **Roadmap to FTQC**: Path from NISQ to fault-tolerant quantum computers

### Learning Outcomes
- Deep understanding of quantum error correction principles
- Knowledge of stabilizer codes and syndrome measurement
- Ability to implement basic quantum error-correcting codes
- Awareness of requirements for fault-tolerant quantum computing

---

## Function Labs: Industry Applications

**Cutting-Edge Quantum Computing Tools and Techniques**

The Function Labs provide hands-on experience with industry-leading quantum computing technologies from partner companies.

### Lab Partners and Focus Areas

#### 1. Algorithmiq - Tensor Error Mitigation (TEM)
- **Advanced Error Mitigation**: Beyond standard techniques
- **Tensor Network Methods**: Efficient classical simulation for benchmarking
- **Noise Characterization**: Understanding and mitigating hardware noise

#### 2. Colibri TD - Quick PDE Solutions
- **Partial Differential Equations**: Quantum approaches to PDEs
- **Time-Dependent Problems**: Simulating dynamic systems
- **Scientific Computing Applications**: Real-world problem solving

#### 3. Global Data Quantum - Quantum Portfolio Optimizer
- **Financial Optimization**: Portfolio selection and risk management
- **QAOA Applications**: Using quantum optimization for finance
- **Risk-Return Tradeoffs**: Multi-objective optimization

#### 4. Kipu - Iskay Quantum Optimizer
- **Hardware-Aware Optimization**: Tailored for specific quantum devices
- **Compression Techniques**: Reducing circuit depth and complexity
- **Performance Enhancement**: Getting more from current hardware

#### 5. Multiverse - Singularity Applications
- **Enterprise Quantum Solutions**: Production-ready quantum applications
- **Hybrid Algorithms**: Combining classical and quantum approaches
- **Industry Use Cases**: Practical quantum advantage

#### 6. Q-CTRL - Performance Management
- **Quantum Control**: Advanced pulse-level optimization
- **Error Suppression**: Dynamic decoupling and optimal control
- **Performance Metrics**: Quantifying and improving quantum operations

#### 7. Qedma - QESEM (Quantum Error Suppression and Error Mitigation)
- **Characterization-Free Methods**: Error mitigation without extensive calibration
- **Scalable Techniques**: Approaches that work on large systems
- **Practical Implementation**: Integration with existing workflows

#### 8. Qunova - HI-VQE (Hardware-efficient VQE)
- **Optimized Ansatzes**: Circuit designs for specific hardware
- **Reduced Gate Counts**: Minimizing circuit depth
- **Chemistry Applications**: Enhanced molecular simulations

### Learning Outcomes
- Exposure to cutting-edge quantum computing technologies
- Understanding of industry approaches to quantum challenges
- Knowledge of production-ready quantum software tools
- Connections between academic concepts and commercial applications

---

## Overall Course Progression

The QGSS curriculum follows a carefully designed progression:

### Week 1-2: Foundations
- **Lab 0**: Environment setup and basic quantum computing
- **Lab 1**: Core quantum phenomena and principles

### Week 3: NISQ Applications
- **Lab 2**: Quantum optimization and error mitigation
- **Lab 3**: Quantum chemistry and VQE

### Week 4: Future of Quantum Computing
- **Lab 4**: Quantum error correction and fault tolerance
- **Function Labs**: Industry applications and advanced techniques

### Skill Development Arc

1. **Introduction**: Getting started with Qiskit and quantum circuits
2. **Understanding**: Deep dive into quantum mechanics principles
3. **Application**: Solving real problems with NISQ algorithms
4. **Advancement**: Error correction and fault-tolerant quantum computing
5. **Industry**: Cutting-edge tools and production applications

---

## Key Takeaways

### Technical Skills Acquired
- Quantum circuit design and implementation
- Running algorithms on real quantum hardware
- Error mitigation and correction techniques
- Application development for optimization and chemistry
- Use of industry-standard quantum software tools

### Conceptual Understanding
- Fundamental quantum mechanics principles
- Differences between classical and quantum information
- Challenges in near-term quantum computing (NISQ era)
- Path to fault-tolerant quantum computing
- Real-world applications of quantum computing

### Career Preparation
- Hands-on experience with IBM Quantum Platform
- Exposure to industry tools and companies
- Understanding of current quantum computing landscape
- Foundation for research or industry roles in quantum computing

---

*This guide summarizes the key concepts from QGSS 2025. For detailed implementations and exercises, refer to the individual lab notebooks.*
