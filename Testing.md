# Testing

*Developed by Leon Kaiser*

Testing is a critical part of maintaining code quality. This project uses pytest for testing.

## Running Tests

```bash
# Run all tests
pytest tests/

# Run tests in a specific file
pytest tests/core/test_physical_model.py

# Run a specific test
pytest tests/core/test_physical_model.py::TestPhysicalNVModel::test_zeeman_splitting

# Run with coverage
pytest --cov=simos_nv_simulator tests/
```

## Test Structure

Tests are organized to match the package structure:

```
tests/
├── core/
│   ├── test_physical_model.py
│   ├── test_quantum_evolution.py
│   └── test_zeeman_effect.py
├── interfaces/
│   └── test_qudi_interface.py
└── utils/
    └── test_helpers.py
```

## Writing Tests

All tests should:
- Be independent of each other
- Clean up any resources they create
- Have descriptive names that indicate what they're testing
- Include assertions that validate the expected behavior

Example test:

```python
def test_zeeman_splitting():
    """Test that Zeeman splitting is proportional to magnetic field."""
    model = PhysicalNVModel()
    
    # Apply different magnetic fields
    field_strengths = [0.0, 0.001, 0.002, 0.005]  # Tesla
    splitting_values = []
    
    for b_field in field_strengths:
        # Apply field along z-axis
        model.apply_magnetic_field([0, 0, b_field])
        
        # Get energy levels
        energy = model.get_energy_levels()
        
        # Calculate splitting between ms=0 and ms=+1
        splitting = energy['ms_plus'] - energy['ms0']
        splitting_values.append(splitting)
    
    # Verify linear relationship with field strength
    for i in range(1, len(field_strengths)):
        ratio = splitting_values[i] / splitting_values[1]
        expected_ratio = field_strengths[i] / field_strengths[1]
        assert abs(ratio - expected_ratio) < 0.01
```
