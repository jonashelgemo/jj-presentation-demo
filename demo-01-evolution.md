# Demo 1: Change Evolution

**Setup**: \`jj new\`

**Commands**:
```bash
jj desc -m "Add demo file"
echo "initial content" > demo.txt
jj log

# Now evolve the same change
echo "more content" >> demo.txt
jj desc -m "Expand demo file with more content"
jj log
```

**Key point**: Same change ID, evolved content!

**Reset**: \`jj new main\`
