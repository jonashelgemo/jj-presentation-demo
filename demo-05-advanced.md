# Demo 5: Advanced Features

**Setup**: \`jj new\`

**Commands**:
```bash
# Basic log shows everything you need
jj log

# Create some test history
jj desc -m "Fix critical bug"
echo "bugfix" > fix.zig
jj new main
jj desc -m "Add cool feature"
echo "feature" > feat.zig

# Simple queries
jj log -r 'description("Fix")'
jj log -r 'heads(all())'

# Operation log (safety net)
jj op log
jj undo
jj op log
```

**Key point**: Simple commands, powerful results!

**Reset**: \`jj new main\`
