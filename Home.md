# SimOS NV Simulator Documentation

Welcome to the documentation for the SimOS NV Simulator, a comprehensive quantum simulator for NV centers in diamond.

*Developed by Leon Kaiser*

This documentation is automatically generated from the source code using both Doxygen and Sphinx.

## Contents

### Core Documentation

- [Physical Model](physical_model.md) - Detailed explanation of NV center physics
- [API Reference](api_reference.md) - Sphinx-generated API documentation
- [Class Reference](class_physical_n_v_model.md) - Doxygen-generated class documentation

### Technical Implementation

- [Quantum Hamiltonian](class_physical_n_v_model.md#_update_hamiltonian) - Full Hamiltonian implementation with strain and hyperfine effects
- [Decoherence Modeling](class_physical_n_v_model.md#_get_c_ops) - Lindblad collapse operators for T1/T2 processes
- [Adaptive Timestep Algorithm](class_physical_n_v_model.md#_get_optimal_timestep) - Efficient time evolution with error control
- [Error Handling](class_physical_n_v_model.md#evolve) - Robust exception handling for quantum simulations

### Physics Background

- [Zero-Field Splitting](physical_model.md#zero-field-splitting) - The D term in the NV Hamiltonian
- [Zeeman Effect](physical_model.md#zeeman-interaction) - Magnetic field interaction
- [Strain Effects](physical_model.md#strain-effects) - Crystal strain influence on energy levels
- [Hyperfine Coupling](physical_model.md#hyperfine-interaction) - Electron-nuclear spin interactions
- [Quantum Decoherence](physical_model.md#quantum-decoherence) - T1 and T2 relaxation processes
