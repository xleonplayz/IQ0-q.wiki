# Code Style

*Developed by Leon Kaiser*

This project follows specific code style guidelines to maintain consistency and quality.

## Python Style Guide

- Follow PEP 8 for general Python style
- Use snake_case for functions and variables
- Use CamelCase for classes
- Add docstrings to all public methods and functions

## Naming Conventions

- Class names: `CamelCase`
- Function/method names: `snake_case`
- Constants: `UPPER_CASE`
- Private methods/attributes: `_prefixed_with_underscore`

## Documentation Style

Example of properly documented function:

```python
def apply_magnetic_field(self, field_vector: List[float]) -> None:
    """
    Apply a magnetic field to the NV center.
    
    Parameters
    ----------
    field_vector : List[float]
        3D vector of magnetic field in [Bx, By, Bz] format, measured in Tesla
        
    Returns
    -------
    None
        
    Examples
    --------
    >>> model = PhysicalNVModel()
    >>> model.apply_magnetic_field([0, 0, 0.001])  # Apply 1 mT along z-axis
    """
    # Implementation...
```

## Import Structure

Organize imports in the following order:
1. Standard library imports
2. Third-party library imports
3. Local application imports

Example:
```python
# Standard library
import os
import sys
from typing import List, Dict, Optional

# Third-party
import numpy as np
from scipy import linalg

# Local application
from simos_nv_simulator.core import utils
from simos_nv_simulator.config import settings
```
