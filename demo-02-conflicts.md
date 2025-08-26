# Demo 2: Working Through Conflicts

**Setup**: \`jj new\`

**Commands**:
```bash
# Create first conflicting change
jj new main
jj desc -m "Set config to version A"
echo "version=A" > config.txt
jj log

# Create second conflicting change
jj new main
jj desc -m "Set config to version B"
echo "version=B" > config.txt

# Find the first change and rebase onto it
jj log
jj rebase -d <change-id-of-version-A>

# Show conflict but keep working!
cat config.txt
jj desc -m "Add new feature despite conflict"
echo "new feature works despite conflict" > feature.zig
jj log
```

**Key point**: Development continues even with conflicts!

**Reset**: \`jj new main\`
