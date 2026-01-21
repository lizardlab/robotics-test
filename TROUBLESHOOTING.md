# Path Follower Troubleshooting Guide

## Changes Made to Fix Issues

### Bug Fixes
1. **Fixed typo in Drivetrain.cpp line 403**: Changed `dy = targetY - currentX` to `dy = targetY - currentY`
2. **Added extensive debugging**: SmartDashboard now shows all path following state

### New Debug Values on SmartDashboard

Check these values to diagnose issues:

#### NetworkTables Connection:
- **PathReady Flag** - Should be `true` after sending path
- **Path Load Status** - Shows detailed loading status
- **PathX/Y/Angles Size** - Should match path length

#### Path Following:
- **Path Loaded** - Should be `true` when path is ready
- **Path Length** - Number of points in path
- **Path Following Active** - `true` when actively following
- **Auto Status** - Current autonomous status
- **Auto Mode** - Which auto mode is running

#### Position Tracking:
- **Current X/Y** - Robot's current position (meters)
- **positionFWDField** - Forward position
- **positionSTRField** - Strafe position
- **Target X/Y** - Where robot is trying to go
- **Path Index** - Current point in path

#### Drive Commands:
- **Command VX** - Forward/backward command (-1 to 1)
- **Command VY** - Strafe command (-1 to 1)
- **Command Rotation** - Rotation command (-1 to 1)
- **Desired Angle** - Direction robot should move
- **Cross Track Error** - Distance from path (meters)

## Diagnostic Steps

### 1. Check NetworkTables Connection

**Python Visualizer:**
- Look for connection status indicator (should be green "Connected to Robot")
- Console should show: "NetworkTables initialized. Waiting for connection..."

**If not connecting:**
- Verify robot IP in line 42 of `path_visualizer_interactive.py`
- For simulator: `'127.0.0.1'`
- For real robot: `'10.XX.XX.2'` or `'roborio-XXXX-frc.local'`
- Make sure robot code is running first

### 2. Check Path Loading

**After sending path from visualizer:**

Check SmartDashboard:
- **PathReady Flag** = `true`
- **PathX Size**, **PathY Size**, **PathAngles Size** should all be the same (e.g., 81)
- **Path Load Status** = "SUCCESS"

**If PathReady Flag is false:**
- Path wasn't sent or NetworkTables not connected
- Try sending path again
- Check visualizer console for errors

**If sizes don't match or are 0:**
- NetworkTables data corruption
- Restart robot code and try again

### 3. Check Autonomous Initialization

**Enable autonomous and check:**
- **Auto Status** = "Following Path" or "No Path Loaded"
- **Auto Mode** = "Path Following"
- **Path Loaded** = `true`

**If Path Loaded is false:**
- Autonomous was enabled before path was sent
- Send path, then disable/re-enable autonomous

### 4. Check Path Following Execution

**During autonomous, verify:**
- **Path Following Active** = `true`
- **Path Index** is increasing (0 → path length)
- **Current X/Y** values are changing
- **Command VX**, **Command VY**, **Command Rotation** are non-zero

**If Path Following Active is false:**
- Path not loaded properly
- Check steps 2 and 3 above

**If commands are zero:**
- Robot might be at exactly the right position (unlikely)
- Check **Current X/Y** vs **Target X/Y**
- May need to increase speed in line 426 of Drivetrain.cpp

### 5. Check Odometry

**Robot must have working odometry for path following:**

Check SmartDashboard:
- **positionFWDField** - Should change as robot moves
- **positionSTRField** - Should change as robot moves
- **Current X/Y** - Should reflect robot position

**If odometry not working:**
- Values stay at 0.0 even when robot moves
- Check gyro is working (GyroValue changing)
- Check wheel encoders are working
- Path following won't work without odometry

### 6. Verify Robot Actually Moves in Teleop

**Before testing autonomous, verify robot drives in teleop:**
- Enable teleop mode
- Try driving with controller
- Robot should respond to joystick inputs

**If robot doesn't move in teleop:**
- Issue is NOT with path follower
- Check motor controllers, CAN IDs, motor inversions
- Check controller connection
- Fix teleop driving first

### 7. Check Field Coordinate System

**Make sure your odometry matches visualizer coordinates:**

Visualizer coordinates:
- X = 0 to 6 meters (left to right)
- Y = 0 to 4 meters (bottom to top)
- Origin at bottom-left

Robot coordinates (check in code):
- **positionSTRField** = X position
- **positionFWDField** = Y position

### 8. Tuning Path Following

**If robot moves but doesn't follow path well:**

Adjust in `Drivetrain.h`:
```cpp
double lookaheadDistance = 0.3;  // Increase for smoother, less precise
double pathFollowP = 1.5;         // Increase for tighter tracking
double pathFollowD = 0.1;         // Increase if oscillating
```

Adjust speed in `Drivetrain.cpp` line 426:
```cpp
double speed = 0.4;  // Increase for faster (0.0 - 1.0)
```

## Common Issues

### "Path Loaded" stays false
- Path not sent from visualizer
- NetworkTables not connected
- Autonomous enabled before path sent

### Robot doesn't move
1. Check teleop works first
2. Check **Command VX/VY/Rotation** are non-zero
3. Check odometry is updating
4. Increase speed value

### Robot moves wrong direction
- Coordinate system mismatch
- Check signs of positionFWDField/positionSTRField
- May need to invert in odometry calculation

### Robot oscillates or unstable
- P gain too high
- Reduce `pathFollowP` value
- Increase `pathFollowD` for damping

### Path following stops immediately
- Robot thinks it reached the end
- Check starting position matches visualizer
- Reset odometry to match starting position

## Quick Test Procedure

1. **Start robot code**
2. **Run visualizer** - Check connection status is green
3. **Place 2-3 waypoints** in visualizer
4. **Generate path**
5. **Send to robot** - Check console for "Path sent successfully!"
6. **Check SmartDashboard**: PathReady Flag = true, Path Loaded = false (until auto enabled)
7. **Enable autonomous**
8. **Check SmartDashboard**: Path Loaded = true, Path Following Active = true
9. **Watch Command VX/VY/Rotation values** - should be non-zero
10. **Watch Path Index** - should increment from 0 to path length

If any step fails, refer to diagnostic steps above.

## Still Having Issues?

Check the console output from both:
- Python visualizer (shows NetworkTables activity)
- Robot code (FRC Driver Station console)

Share SmartDashboard screenshots showing:
- All "Path*" values
- All "Command*" values
- Current X/Y values
- Auto Status/Mode
