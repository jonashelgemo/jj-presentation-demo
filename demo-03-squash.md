# Demo 3: Squash Workflow

**Setup**: \`jj new main\` (we'll use existing files)

**Commands**:
```bash
# Start messy development
jj desc -m "WIP: adding new feature"
echo "// Adding new functionality" >> main.zig
echo "// TODO: implement properly" >> main.zig

# Squash and improve
jj squash
jj desc -m "Implement better version"
echo "const std = @import(\"std\");" > main.zig
echo "pub fn main() void {" >> main.zig
echo '    std.debug.print("Hello from improved version!\n", .{});' >> main.zig
echo "}" >> main.zig

# Squash and polish
jj squash
jj desc -m "Add proper error handling"
echo "const std = @import(\"std\");" > main.zig
echo "pub fn main() !void {" >> main.zig
echo "    const stdout = std.io.getStdOut().writer();" >> main.zig
echo '    try stdout.print("Hello from polished version!\n");' >> main.zig
echo "}" >> main.zig

jj show
jj log
```

**Key point**: Clean final history despite messy development!

**Reset**: \`jj new main\`
