# Push Swap - Sorting Algorithm Project

## Overview

Stack sorting algorithm implemented in C as part of the 42 School bonus project "Push Swap". The goal is to sort a set of integers stored on two stacks (A and B) using only three basic operations, with the primary constraint being minimization of total operations.

## Operations Available

| Operation | Description |
|-----------|-------------|
| sa / sb | Swap top two elements on stack A/B |
| ss | Swap both stacks simultaneously |
| pa | Push element from B to A |
| pb | Push element from A to B |
| ra / rb | Rotate stack A/B clockwise |
| rr | Rotate both stacks simultaneously |
| rra / rrb | Reverse rotate stack A/B counter-clockwise |

## Constraints

- **Input**: Random integers in range [-2147483648 ; 2147483647]
- **No duplicates**: All integers must be unique
- **Optimal operations**: Less than 500 operations for 100 elements
- **Validation**: Checker program included to verify solution correctness

## Build Instructions

```bash
make          # Compile the main program and checker
make clean    # Remove object files (*.o)
make fclean   # Remove all generated files (including binaries)
make re       # Clean and rebuild
```

### Debug Mode

For debugging:

```bash
make debug    # Compile with debugging symbols and run tests
```

Usage:
```bash
./push_swap <list_of_integers>
./checker <list_of_integers>  # Verify solution
```

## Performance Metrics

| Metric | Value |
|--------|-------|
| Time complexity | O(n²) worst case |
| Average operations (100 elements) | ~350-450 |
| Execution time | < 1 second |
| Memory usage | Optimized, no leaks detected |

## Algorithm Approach

The implementation uses a combination of:
1. Initial analysis of the input array
2. Strategic placement of pivot elements
3. Efficient stack operations to minimize movements
4. Optimization for specific patterns (already sorted, reverse sorted)

## Academic Context

This bonus project is part of the "Algorithms" module at 42 School. It evaluates the ability to design efficient algorithms under strict constraints and optimize solutions to minimize operations.

## Testing Checklist

- [ ] All integers are within valid range
- [ ] No duplicate values in input
- [ ] Solution sorts correctly for random inputs
- [ ] Operation count stays below threshold for large inputs
- [ ] Checker validates the solution

## Links

- [42 School](https://www.42network.org/)
- [My GitHub](https://github.com/Nicollito)
- [LinkedIn Profile](https://www.linkedin.com/in/nicolas-madelaine-7211b22b2/)
