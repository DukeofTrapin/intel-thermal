# Intel Mac Thermal Monitor

Real-time CPU temperature, fan speed, and thermal level monitoring for Intel Macs.

## Commands
```bash
thermal status   # Show current temps (default)
thermal watch    # Live monitor with alerts
thermal json     # JSON output for scripts
```

## Install
```bash
sudo cp ~/.openclaw/skills/intel-thermal/bin/thermal /usr/local/bin/thermal
```

## Usage Examples
```bash
# Quick status check
thermal

# Watch temps with alert at 90°C
thermal watch 90

# Get JSON for scripting
thermal json
```

## Output

- 🟢 Cool (< 65°C)
- 🟡 Warm (65-80°C)  
- 🔴 Hot (> 80°C)

## Requirements

- Intel Mac (x86_64)
- macOS with powermetrics
- sudo access

## Credits

Built by @DukeofTrapin for Intel Mac users
