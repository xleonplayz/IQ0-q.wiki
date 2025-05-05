# Quick Start Guide

*Developed by Leon Kaiser*

This guide provides simple examples to get started with the SimOS NV Simulator.

## Basic Simulation

```python
from simos_nv_simulator.core.physical_model import PhysicalNVModel

# Create NV model with default parameters
nv = PhysicalNVModel()

# Set magnetic field (in Tesla)
nv.set_magnetic_field([0, 0, 0.005])

# Apply microwave drive
nv.apply_microwave(frequency=2.87e9, power=-20.0, on=True)

# Run simulation for 1 microsecond
nv.simulate(dt=1e-9, steps=1000)

# Get fluorescence count rate
counts = nv.get_fluorescence()
print(f"Fluorescence counts: {counts}")
```

## Running a Simple Experiment

```python
from simos_nv_simulator.core.physical_model import PhysicalNVModel

# Create model
nv = PhysicalNVModel()

# Set up Rabi oscillation experiment
resonance_frequency = 2.87e9  # Hz
mw_powers = [-20, -15, -10, -5, 0]  # dBm
results = {}

# Perform experiment with different powers
for power in mw_powers:
    nv.reset_state()
    nv.apply_microwave(frequency=resonance_frequency, power=power, on=True)
    
    # Simulate for 1 microsecond with 100 time points
    result = nv.simulate_state_evolution(max_time=1e-6, num_points=100)
    
    # Store result
    results[power] = result.populations['ms0']
    
# Plot results (requires matplotlib)
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 6))
for power, pop in results.items():
    plt.plot(result.times * 1e9, pop, label=f"{power} dBm")
    
plt.xlabel('Time (ns)')
plt.ylabel('ms=0 Population')
plt.title('Rabi Oscillations vs Microwave Power')
plt.legend()
plt.grid(True)
plt.show()
```
