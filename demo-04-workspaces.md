# Demo 4: Multiple Workspaces

**Setup**: \`jj new\`

**Commands**:
```bash
# Create test workspace
jj workspace add ../testing

# Create some work to test
jj desc -m "Add test suite"
echo "test suite placeholder" > tests.zig
jj log

# Go to test workspace
cd ../testing
jj edit <change-id>  # Use actual ID from log above
echo "# Running long test suite..." >> tests.zig

# Back to main development
cd ../jj-presentation-demo
jj desc -m "More development while tests run"
echo "continued development" > more-work.zig

jj workspace list
jj log
```

**Key point**: Parallel work in multiple directories!

**Cleanup**:
```bash
jj workspace remove ../testing
```

**Reset**: \`jj new main\`
