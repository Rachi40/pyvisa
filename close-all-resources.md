Close the other resources when closing one of them fails

## Summary

`ResourceManager.close()` closes the open resources one after the other and stops at the first error. If one instrument was unplugged or its connection is lost, the instruments after it stay open, and so does the resource manager itself. The same happens at the end of a `with` block.

Now all the resources and the resource manager are closed first. Then the first error is raised, as before, so that it isn't hidden. Further errors are logged at debug level.

`Resource.close()` itself doesn't change. It still keeps the session if closing fails, as the existing tests expect.

## News fragment

- [x] User-visible changes should add a Towncrier fragment: `newsfragments/+close-all-resources.bugfix.rst`
- [x] Chosen fragment type: `bugfix`

## Testing

The new tests use the synthetic backend of `test_resource_close.py`. Three resources are open and closing the first one fails. They fail without the change.

The full test suite passes (297 passed; the 151 tests that need instruments are skipped). ruff and mypy pass.

Assisted by Claude Code
