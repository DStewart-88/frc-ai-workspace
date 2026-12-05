---
title: What porting a 2026 robot to Systemcore took — 3476's code, roboRIO vs Systemcore
status: reference
date: 2026-12-05
source: FRC3476/FRC-2026-Public @ f531ed3 (main, Dec 3 2026), folders Rebuilt-Roborio vs Rebuilt-Systemcore; WPILib 2027 changelog (through Alpha 8), Utility mode page, Timer and NiDsXboxController javadoc, 2027 FIRST Driver Station blog, CTRE Phoenix 6 Utils javadoc (26.70.0-alpha-2), all read 2026-12-05
superseded_by:
---

# Porting a 2026 robot to Systemcore: what 3476's code shows

Team 3476 published the same 2026 robot's code twice: the in-season roboRIO version and the offseason Systemcore version, which they say ran at two offseason events. Comparing the two shows what a real port took, beyond the general list in `knowledge/control-system.md`.

**How to read this:**
- **Checked** means confirmed in WPILib's or CTRE's own docs (links at the end).
- **Code only** means seen in 3476's code but not yet in published docs. The docs stop at Alpha 8 and lag the code.
- 3476 didn't publish build or vendordep files, so the exact WPILib and Phoenix prerelease versions are unknown. The code uses Alpha 8 renames, so it's at least that new.
- Their Systemcore folder also holds offseason feature work (current-limit switching, a tilt-recovery routine, tests). This doc covers only the changes the port forced.

## The short version

- **Most of the diff is mechanical:** a package rename, WPILib constants in ALL_CAPS, and a few renamed classes. The VS Code importer handles much of this.
- **Phoenix 6's device API didn't change.** TalonFX controls, configs, status signals, CANcoder, CANrange, CANdi and CANdle code carried over unchanged. CTRE's swerve API had a few renames.
- **Four areas need real decisions:**
    - the driver controller layout (NI DS vs FIRST DS)
    - dashboards, since SmartDashboard and Sendable are gone
    - the CAN bus plan
    - the brownout setting
- **One thing to verify before trusting it:** vision timestamps fed to CTRE's swerve pose estimator.

## 1. Mechanical renames

| roboRIO (2026) | Systemcore (2027) | Status |
|---|---|---|
| `edu.wpi.first.*` | `org.wpilib.*`, with sub-packages regrouped, e.g. `wpilibj2.command` → `command2`, `wpilibj.Timer` → `system.Timer`, `math.system.plant.DCMotor` → `math.system.DCMotor` | Checked (Alpha 5) |
| `Rotation2d.kZero`, `Rotation2d.kPi`, `Pose2d.kZero` | `ZERO`, `PI` | Checked (ALL_CAPS, Alpha 7) |
| `Alliance.Red`, `Color.kWhite`, `InterruptionBehavior.kCancelIncoming`, `DebounceType.kFalling` | `RED`, `WHITE`, `CANCEL_INCOMING`, `FALLING` | Checked (ALL_CAPS) |
| `RumbleType.kBothRumble` | Two calls: `LEFT_RUMBLE` and `RIGHT_RUMBLE` | Code only |
| CTRE enums, e.g. `NeutralModeValue.Brake` | Unchanged; ALL_CAPS is WPILib only | Code only |
| `LinearSystemId.*` (sim models) | `Models.*`, e.g. `Models.flywheelFromPhysicalConstants` | Code only |
| `MathUtil.clamp` | Java's own `Math.clamp`; other `MathUtil` methods stay | Code only |
| `new Alert(text, AlertType.kWarning)` | `new Alert(group, key, text, Level.MEDIUM)` | Code only |
| `Main` in the robot package | `first.Main` from the template, still `RobotBase.startRobot(Robot::new)` | Code only |

## 2. Robot lifecycle and commands

- **Test mode is now Utility mode:** `testInit`/`testPeriodic`/`testExit` become `utilityInit`/`utilityPeriodic`/`utilityExit`. *Checked* (Alpha 5, Utility mode page). 3476's pit-check routines moved there unchanged.
- **`command.schedule()` becomes `CommandScheduler.getInstance().schedule(command)`.** *Checked:* deprecated in Alpha 2.
- **`Threads.setCurrentThreadPriority(true, prio)` now takes one argument;** 0 means a normal, non-real-time thread. *Code only.*
- **`LiveWindow` is gone.** Its `disableAllTelemetry()` call is commented out. *Code only.*
- **3476 commented out their `loopFunc()` override** (loop timing) and gave no reason. If we time loops the same way, check whether it still compiles.
- **They stayed on Commands v2.** Commands v3, Tunables and OpModes aren't used in the competition folder. Their separate `-dev` folder experiments with OpModes and renames their packages to `first.*`; it wasn't run at events.

## 3. Driver Station and controllers

**The DriverStation class is split.** *Checked* (Alpha 5); the classes marked below are code only.

| 2026 | 2027 |
|---|---|
| `DriverStation.isEnabled()`, `isDisabled()`, `isFMSAttached()` | `org.wpilib.driverstation.RobotState.*`, fully qualified because 3476 has its own `RobotState` class |
| `DriverStation.getAlliance()`, `getGameSpecificMessage()` | `MatchState.getAlliance()`, `MatchState.getGameData()` |
| `DriverStation.reportWarning/reportError` | `DriverStationErrors.*` (code only) |
| `DriverStation.silenceJoystickConnectionWarning` | `DriverStationBackend.silenceJoystickConnectionAlert` (code only) |

**An Xbox controller maps differently under the old NI Driver Station and the new FIRST Driver Station.** This is the port's biggest behavioral trap.

- *Checked:* WPILib's `NiDsXboxController` says correct mapping is guaranteed only for Microsoft controllers through the official NI DS. The new FIRST DS reads gamepads through SDL.
- 3476 wrapped both classes (`CommandNiDsXboxController` and `CommandXboxController`) behind one interface. A dashboard chooser picks the layout, and the choice applies only while the robot is disabled.
- Their notes on the FIRST-DS class (*code only*):
    - **Deadbands:** the FIRST-layout class applies default deadbands, so they set them to zero to avoid a second deadband on top of their own.
    - **Trigger getters:** the names differ (`getLeftTriggerAxis()` vs `getLeftTrigger()`).
    - **D-pad:** `dpadUp()` is also true on the diagonals. To match the old `povUp()` (exactly 0°), they AND out left, right and down.
- They log the raw axes, buttons, POV, device name and gamepad type every loop, even while disabled. That makes a mapping problem visible in the log.

## 4. Dashboards and telemetry

*Checked:* SmartDashboard, SendableChooser and Sendable are replaced by the Telemetry and Tunables APIs (Alpha 7). How 3476 handled it:

- **`SmartDashboard.putBoolean/putNumber` became direct NetworkTables writes to the `SmartDashboard` table.** Existing Elastic layouts keep working with no dashboard changes.
- **`SendableChooser` became AdvantageKit's `LoggedNetworkChooser`** at `/SmartDashboard/Auto Chooser`, so the chooser also appears in the log.
- **`SmartDashboard.putData("Field", field2d)` became `Telemetry.log("Field", field2d)`.**
- **Custom `Sendable` classes became `TelemetryLoggable`:** `initSendable(builder)` → `logTo(TelemetryTable table)`, plus `getTelemetryType()`.
- **Tunables:** they kept AdvantageKit-style `LoggedTunableNumber`, not the new Tunables API.

## 5. Logging

- **The log directory moved from `/home/lvuser/logs` to `/home/systemcore/logs`** (internal flash), created with `mkdirs()` and an error report if that fails. This matches `knowledge/control-system.md`.
- **AdvantageKit:** `RLOGServer` is gone; they use `NT4Publisher` when no FMS is attached. `WPILOGWriter`, `LoggedRobot`, `recordOutput` and AutoLogged inputs are unchanged.
- **CTRE's automatic hoot logging is switched off** with `SignalLogger.enableAutoLogging(false)`, with a warning if that fails. No reason is given. On internal flash it would add a second set of log files.
- **Their `BatteryLogger` builds a power budget with no PDH.** It sums each subsystem's motor supply current and adds fixed allowances, carrying over 2.0 A for the controller from the roboRIO.
    - It takes absolute values, so regenerated current counts as draw.
    - Neither version logs a PDH.

## 6. CAN and Phoenix 6

**Bus layout** (from `RobotConfig` and each subsystem's constants):

| | roboRIO (2026) | Systemcore |
|---|---|---|
| Swerve (8 motors, 4 CANcoders) | CANivore "DRIVE" | CANivore (named "MISC", the old mechanism CANivore) |
| Shooter (4 motors) and hood | CANivore "MISC" | `CAN_S1` |
| Box, feeders, hopper, intake pivot and its CANcoder | CANivore "MISC" | `CAN_S2` |
| Intake roller left; CANdle | CANivore "MISC" | `CAN_S0` |
| Intake roller right | CANivore "MISC" | `CAN_S4` |
| `CAN_S3` | — | Declared but unused. The code comments put pivot and hopper there, but the code puts them on S2. |

**What the layout shows:**

- One CANivore was retired, and the mechanisms were spread over four of the five built-in buses.
- The two intake rollers sit on different buses, S0 and S4. No reason is given.
- A CANivore can host a bus in 2027 only (see `knowledge/decisions.md` and the Nov 28 digest summary).

**Phoenix 6 changes:**

- `new CANBus(CANPort.CAN_S0)`: Phoenix's `CANBus` takes WPILib's `CANPort` enum directly. *`CANPort` checked* (Alpha 7); the Phoenix constructor is code only.
- `SwerveDrivetrainConstants.withCANBusName(name)` → `.withNetwork(canBus)`.
- `setOperatorPerspectiveForward` → `setOperatorForwardDirection`.
- `SwerveRequest.ApplyRobotSpeeds().withSpeeds()` → `ApplyRobotVelocity().withVelocity()`; `SwerveDriveState.ModuleStates` → `ModuleVelocities`.

## 7. Kinematics, time and fields

- **Kinematics.** *Checked* ("replace instances of speeds with velocities", Alpha 8); the exact names are code only.
    - `ChassisSpeeds` → `ChassisVelocities`, and `vxMetersPerSecond` → `vx`.
    - `ChassisSpeeds.fromRobotRelativeSpeeds(s, rot)` → `s.toFieldRelative(rot)`.
    - `toChassisSpeeds` → `toChassisVelocities`.
    - `SwerveModuleState.speedMetersPerSecond` → `SwerveModuleVelocity.velocity`.
- **Time.** `Timer.getFPGATimestamp()` → `Timer.getMonotonicTimestamp()`, in seconds. *Checked* (Timer javadoc; "FPGA clock renamed monotonic clock", Alpha 5). Raw integer timestamps are now nanoseconds (Alpha 7), but the double-seconds getters 3476 uses are unaffected.
- **Fields.** `AprilTagFieldLayout.loadField(AprilTagFields.k2026RebuiltWelded)` → `Field.loadField(Fields.FRC_2026_REBUILT_WELDED)`. *Checked:* AprilTag fields are now part of a `Fields` class.
- **PhotonLib** code was unchanged apart from the field type.

## 8. Brownout

- 3476 changed `RobotController.setBrownoutVoltage(6)` to `setBrownoutVoltages(5.0, 5.5)`. *Code only.*
- The published 2027 API page still shows a single `SetBrownoutVoltage` with roboRIO wording. Nothing documents what each of the two values means.
- This is the same open item as in `knowledge/control-system.md`. Don't copy these numbers until the meaning is documented.

## 9. Simulation and tests

- maple-sim (the physics simulator) is copied into `frc/lib/MapleSim` (MIT license) rather than used as a dependency, presumably because no 2027 build existed yet.
- `RoboRioSim` still exists, under `org.wpilib.simulation`.
- 19 JUnit test files exist only in the Systemcore version: controls, subsystems and flywheel tuning. The roboRIO version has none.

## What this means for our port

| Area | What to do | Failure symptom if missed |
|---|---|---|
| Controller layout | Decide which Driver Station drivers practice and compete on, and use the matching controller class. Log raw HID data as 3476 does. | Buttons or axes do the wrong thing; triggers read 0; the d-pad fires on diagonals |
| Deadbands | Check for default deadbands in the FIRST-layout class before adding our own | Sluggish response near center, or a larger dead zone than intended |
| Vision timestamps | 2026 code converted vision timestamps with CTRE's `Utils.fpgaToCurrentTime()`. It's gone from the 2027 Phoenix alpha (*Checked*: 26.70.0-alpha-2 has only `getCurrentTime` and `getMonotonicTime`). 3476 passes timestamps straight through. Log CTRE's current time and WPILib's monotonic time side by side on a real unit before trusting pose fusion. | Pose lags or jumps while moving, despite good tags |
| Dashboards | Choose between writing raw values to the `SmartDashboard` table (old layouts keep working) and moving to Telemetry | Blank dashboard widgets; no auto chooser |
| CAN plan | Assign subsystems to buses deliberately and record it in `knowledge/robot-2027.md`. Our health monitor checks per bus (`knowledge/logging.md` §5). | Devices missing at enable; one bus overloaded |
| Logs | Pitwall fetch path `/home/systemcore/logs`. Decide whether CTRE hoot logs should be on. | Pitwall finds no logs; storage fills |
| Brownout | Find out what the two `setBrownoutVoltages` values mean before setting them | Outputs cut earlier or later than expected |
| Utility mode | Rename any test-mode code | Pit-check routines never run |

A fresh session should spot-check the "Code only" rows against the WPILib release notes at kickoff, since several will change before release.

## Sources

- 3476 code: https://github.com/FRC3476/FRC-2026-Public (commit f531ed3; folders `Rebuilt-Roborio`, `Rebuilt-Systemcore`)
- 3476's release post: https://www.chiefdelphi.com/t/code-orange-3476-cad-and-code-release-2026/526692
- WPILib "New for 2027": https://docs.wpilib.org/en/latest/docs/yearly-overview/yearly-changelog.html
- Using Utility Mode: https://docs.wpilib.org/en/latest/docs/software/basic-programming/using-utility-mode.html
- Timer (2027 Java): https://github.wpilib.org/allwpilib/docs/2027/java/org/wpilib/system/Timer.html
- RobotController (2027 C++): https://github.wpilib.org/allwpilib/docs/2027/cpp/classwpi_1_1_robot_controller.html
- NiDsXboxController (2027 Java source): https://github.wpilib.org/allwpilib/docs/2027/java/src-html/org/wpilib/driverstation/NiDsXboxController.html
- The 2027 FIRST Driver Station: https://wpilib.org/blog/the-2027-first-driver-station
- CTRE Phoenix 6 Utils (26.70.0-alpha-2): https://api.ctr-electronics.com/phoenix6/latest/java/com/ctre/phoenix6/Utils.html
