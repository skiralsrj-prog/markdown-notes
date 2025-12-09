# Python Cheatsheet

## Data Structures

```python
# List comprehension
squares = [x**2 for x in range(10)]

# Dict comprehension
mapping = {k: v for k, v in pairs}

# Set operations
a | b   # union
a & b   # intersection
a - b   # difference
```

## File I/O

```python
with open('file.txt', 'r') as f:
    content = f.read()

from pathlib import Path
text = Path('file.txt').read_text()
```

## Error Handling

```python
try:
    risky()
except ValueError as e:
    print(f'Error: {e}')
finally:
    cleanup()
```
