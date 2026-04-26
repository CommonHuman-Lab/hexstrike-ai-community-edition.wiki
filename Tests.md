# Run Tests

The test suite uses [pytest](https://pytest.org) and the Flask test client — no running server or external tools required.

```bash
# Activate the virtual environment
source nyxstrike-env/bin/activate

# Install pytest (one-time)
pip3 install pytest

# Run the full test suite
pytest tests/

# Run with verbose output
pytest tests/ -v
```
