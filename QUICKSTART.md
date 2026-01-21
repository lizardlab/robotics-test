# Quick Start Guide - Interactive Path Planner

## Installation

1. **Install Python dependencies:**
   ```bash
   pip install pynetworktables
   ```

2. **Configure NetworkTables connection:**
   Edit `src/main/deploy/path_visualizer_interactive.py` line 41:
   ```python
   NetworkTables.initialize(server='127.0.0.1')  # Change to your robot IP
   ```
   - For simulator: `'127.0.0.1'`
   - For real robot: `'10.XX.XX.2'` (replace XX.XX with team number)

## Usage

### Step 1: Start Robot Code
Deploy and run your robot code (or simulation)

### Step 2: Launch Visualizer
```bash
python src/main/deploy/path_visualizer_interactive.py
```

### Step 3: Design Path
1. Select starting position from dropdown (Position 1, 2, or 3)
2. Click on field to place first waypoint
3. Move mouse to set robot angle
4. Click again to confirm
5. Repeat for additional waypoints
6. Click "Generate Path"
7. Click "Send to Robot"

### Step 4: Run Autonomous
Enable autonomous mode on robot - it will automatically follow the path!

## Field Coordinates
- **Field Size**: 4m (height) x 6m (width)
- **Origin**: Bottom-left corner
- **Coordinate System**: Standard X-Y with angles in degrees (0° = right, 90° = up)

## Starting Positions
- **Position 1 (Left)**: (0.5, 2.0) meters
- **Position 2 (Center)**: (3.0, 2.0) meters
- **Position 3 (Right)**: (5.5, 2.0) meters

## Tuning (Optional)

If path following needs adjustment, edit `src/main/include/Drivetrain.h`:
```cpp
double lookaheadDistance = 0.3;  // Increase for smoother paths
double pathFollowP = 1.5;         // Increase for tighter tracking
double pathFollowD = 0.1;         // Increase for stability
```

Also in `src/main/cpp/Drivetrain.cpp` line 415:
```cpp
double speed = 0.4;  // Adjust robot speed (0.0 - 1.0)
```

## Troubleshooting

**NetworkTables not connecting?**
- Check robot IP address in line 41
- Ensure robot code is running
- Verify network connection

**Path not loading?**
- Check SmartDashboard for "Path Loaded" status
- Verify path was sent before enabling autonomous

**Robot not following path?**
- Ensure odometry is working (check positionFWDField/positionSTRField)
- Verify gyro is functioning
- Robot must start at selected starting position

## SmartDashboard Values to Monitor
- Path Loaded
- Path Index
- Cross Track Error
- Target X/Y/Angle
- Path Complete
- Auto Status

For detailed documentation, see `src/main/deploy/PATH_PLANNER_README.md`
