# Build and first-power workflow

[Project](../readme.md) · [BOM](BOM.md) · [Print inventory](PRINTING.md) · [Troubleshooting](TROUBLESHOOTING.md)

Use this checklist alongside the [XGO-Duck Wiki](https://wiki.xgorobot.com/kb/the-xgo-series-robot/models/duck). Follow its assembly illustrations and wiring instructions for your hardware version. The sequence below adds preparation and inspection checkpoints.

## 1. Establish a matched build

Record the hardware, runtime and RL revisions you use. Inventory the BOM, identify every printed part and check the actuator model. Obtain the battery/power details in [BOM.md](BOM.md) before powering the board. Keep a multimeter, the appropriate screwdrivers, cable labels and a stable robot support available. Choose print settings only after validating fit on a representative bearing/servo interface.

## 2. Prepare the board and individual servos

Inspect the assembled expansion board against the files for its revision, including component orientation and shorts. For V1.1, use the [silkscreen layout](../PCBA/SilkscreenLayout/ArduinoUnoQV1.1.pdf) and [production documents](../PCBA/ProductionDocuments/); for older boards, use the [archive](../PCBA/archive/pre-V1.1/).

Deploy the [runtime](https://github.com/LuwuDynamics/xgoduck_runtime_arduino) on Uno Q before configuring servos. Connect **one servo at a time**. In Servo setup, assign unique IDs 10–14, 20–24 and 30–34, center at raw 2047, then write stored gains according to the runtime guide. Label each servo. Duplicate IDs can receive the same write.

## 3. Follow the Wiki assembly instructions

Open the [XGO-Duck Wiki](https://wiki.xgorobot.com/kb/the-xgo-series-robot/models/duck) and follow the servo setup and robot assembly/audio-video wiring sections in order. Use the illustrated steps for component orientation, servo placement, fasteners and cable routing.

Before closing each section, check that the harness cannot be pinched and has slack through the intended movement. Compare mirrored parts to the photos; do not assume left and right mountings are identical. Do not force printed bearing seats or infer tightening torque from screw size.

## 4. Inspect before enabling motion

- All 15 unique IDs answer; the mouth is ID 34.
- Mechanical assembly matches the Wiki instructions and cables clear the joints.
- Polarity and supply limits have been confirmed from the matched hardware revision.
- The robot is supported with joints clear of hands and obstructions.
- The runtime reports fresh MCU feedback and a working IMU.

## 5. Calibrate, then test in stages

Use the runtime calibration procedure. Starting calibration commands the servos to raw 2047 and can move them. Factory zero values are a reference from another assembly, not a substitute for calibrating your robot. A per-joint mechanical-zero photo set is still needed for unambiguous first-time reproduction; obtain it before completing zero calibration.

Back up `data/zero_pos.json` privately. Start with inference only, then a supported default-pose test, then low-command walking on a clear level surface. Check torque-off behavior before testing pick or recovery. A torque-off robot can collapse; use a support. Stop on unexpected direction, binding, heat or unstable feedback and diagnose before retrying.

## Record your build

Record printer/material/profile, board revision, servo supplier/firmware, power pack, three repository commits, policy hashes, calibration date and motion-test observations. These details make a useful issue report and let another maker repeat your result.
