# Contributing

*Developed by Leon Kaiser*

Thank you for your interest in contributing to the SimOS NV Simulator project. This page provides guidance on how to contribute effectively.

## Development Setup

1. Fork the repository on GitHub
2. Clone your fork locally
3. Install development dependencies:
   ```bash
   pip install -e ".[dev]"
   ```
4. Create a new branch for your feature or bugfix

## Code Style

This project follows PEP 8 with some modifications:
- Line length limit: 100 characters
- Use type annotations for parameters and return values
- Documentation follows NumPy style

## Testing

All new code should include appropriate tests:
```bash
# Run all tests
pytest tests/

# Run specific test file
pytest tests/core/test_physical_model.py

# Run with coverage
pytest --cov=simos_nv_simulator tests/
```

## Pull Request Process

1. Ensure all tests pass
2. Update documentation as needed
3. Add your changes to the CHANGELOG.md file
4. Submit a pull request with a clear description of the changes
