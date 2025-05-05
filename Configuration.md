# Configuration

*Developed by Leon Kaiser*

The simulator can be configured with various parameters to model different NV center environments.

## Basic Configuration

```python
model = PhysicalNVModel({
    'zero_field_splitting': 2.87e9,  # Hz
    'gyromagnetic_ratio': 28.0e9,    # Hz/T
    'T1': 1e-3,                      # seconds
    'T2': 1e-6,                      # seconds
    'strain_e': 0.0,                 # Strain parameter E
    'strain_d': 0.0,                 # Strain parameter D
    'temperature': 298,              # Kelvin
})
```

## Available Configuration Parameters

| Parameter | Description | Default Value | Units |
|-----------|-------------|--------------|-------|
| `zero_field_splitting` | D term in Hamiltonian | 2.87e9 | Hz |
| `gyromagnetic_ratio` | Electron gyromagnetic ratio | 28.0e9 | Hz/T |
| `T1` | Longitudinal relaxation time | 1e-3 | seconds |
| `T2` | Transverse relaxation time | 1e-6 | seconds |
| `T2_star` | Inhomogeneous dephasing time | 0.5e-6 | seconds |
| `strain_e` | E strain component | 0.0 | Hz |
| `strain_d` | D strain component | 0.0 | Hz |
| `temperature` | Operating temperature | 298 | Kelvin |
| `excitation_saturation_power` | Laser power for saturation | 10.0 | mW |
| `optical_transition_time` | Time for ground to excited transitions | 10e-9 | seconds |
| `excited_state_lifetime` | Lifetime of excited state | 12e-9 | seconds |
| `fluorescence_rate_ms0` | Photon count rate for ms=0 | 250e3 | counts/s |
| `fluorescence_rate_ms1` | Photon count rate for ms=±1 | 150e3 | counts/s |
| `background_count_rate` | Background fluorescence | 10e3 | counts/s |
| `decoherence_model` | Model type for decoherence | "markovian" | string |
| `include_nitrogen_nucleus` | Include N14/N15 nucleus | False | boolean |
| `nitrogen_isotope` | Nitrogen isotope | 14 | integer |

## Advanced Configuration Examples

### High-Fidelity NV

```python
high_fidelity_nv = PhysicalNVModel({
    'T1': 10e-3,                # 10 ms T1
    'T2': 2e-3,                 # 2 ms T2
    'T2_star': 5e-6,            # 5 μs T2*
    'strain_e': 1e6,            # 1 MHz strain
    'temperature': 10,          # 10 K (cryogenic)
    'decoherence_model': "non-markovian"
})
```

### Room Temperature NV

```python
room_temp_nv = PhysicalNVModel({
    'T1': 1e-3,                 # 1 ms T1
    'T2': 0.5e-6,               # 500 ns T2
    'T2_star': 0.1e-6,          # 100 ns T2*
    'temperature': 298,         # 298 K (room temperature)
    'background_count_rate': 20e3 # Higher background counts
})
```
