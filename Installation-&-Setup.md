# Installation & Setup

*Developed by Leon Kaiser*

## Requirements

- Python 3.9 or higher
- NumPy
- SciPy
- Optional: SimOS package

## Installation Steps

```bash
# Clone the repository
git clone https://github.com/xleonplayz/IQ0-q.git
cd IQ0-q

# Install in development mode
pip install -e .
```

## Verification

To verify your installation:

```python
from simos_nv_simulator.core.physical_model import PhysicalNVModel

# Create model instance
model = PhysicalNVModel()
print("Installation successful!")
```
