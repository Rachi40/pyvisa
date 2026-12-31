Report invalid ASCII data when reading into a NumPy array

## Summary

`query_ascii_values(..., container=np.array)` can return wrong data without an error:

- With NumPy 2.2 and older, `np.fromstring` stops at the first value it can't read and returns the values before it, with only a `DeprecationWarning`, which Python hides by default. For the answer `1.5,2.5,OVLD,4.5` the result is `[1.5, 2.5]`. NumPy 2.2 is the last version for Python 3.10, which PyVISA supports.
- With every NumPy version, an answer that is only a line ending gives `[-1.0]`, a value that the instrument never sent.

Invalid data now raises a `ValueError` with every NumPy version. NumPy 2.3 and newer already do this, and so does `container=list`. An answer without values gives an empty array.

## News fragment

- [x] User-visible changes should add a Towncrier fragment: `newsfragments/+ascii-ndarray-invalid-data.bugfix.rst`
- [x] Chosen fragment type: `bugfix`

## Testing

The new tests fail without the change. The full test suite passes with NumPy 2.2.6 and 2.4.6 (310 passed; the 151 tests that need instruments are skipped). ruff and mypy pass.

I also parsed 30,000 random answers with several separators, before and after the change. With the change, NumPy 2.2.6 and 2.4.6 give the same results, and wherever `np.array` and `list` both return values, the values are equal.

Assisted by Claude Code
