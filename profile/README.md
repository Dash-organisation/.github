# DASH-01

DASH-01 is a biped robot of about 14.4 kg, built and run by EPFL students. Six CubeMars motors (4× AKE90-8, 2× AK60-39) are driven over CAN by a Raspberry Pi 3B. Its policies are trained with reinforcement learning in MuJoCo. On the robot, the control loop targets 100 Hz and runs at 91 to 95 Hz.

## Start here

1. Open [`dash-sim2real`](https://github.com/Dash-organisation/dash-sim2real) and read its README. Section 2 runs the standing demo, after [`docs/howto/run_demo.md`](https://github.com/Dash-organisation/dash-sim2real/blob/main/docs/howto/run_demo.md).
2. Read [`docs/sim2real/README.md`](https://github.com/Dash-organisation/dash-sim2real/blob/main/docs/sim2real/README.md): the state of the robot tests, the open gaps between robot and simulation, and the dated journals.
3. To continue the training, follow [`docs/howto/continue_training.md`](https://github.com/Dash-organisation/dash-sim2real/blob/main/docs/howto/continue_training.md).

## Repositories

| Repo | Role | Status |
| --- | --- | --- |
| [`dash-sim2real`](https://github.com/Dash-organisation/dash-sim2real) | robot stack, training code, model of the current robot, sim-to-real journals, how-tos | active |
| [`dash-reports`](https://github.com/Dash-organisation/dash-reports) | experiment records, RL reports and galleries, raw robot logs, research studies, semester journal | active |
| [`dash-cad`](https://github.com/Dash-organisation/dash-cad) | Fusion CAD, Fusion → MuJoCo pipeline, spare parts to print, calibration jig | active |
| [`nathmo/running_robot`](https://github.com/nathmo/running_robot) | archive: Nathann's original repo, history up to 2026-09-30 | frozen |
| [`leorizkallah/DASH-01`](https://github.com/leorizkallah/DASH-01) | archive: the continuation, October–November 2026 (Léo-Paul's RL branches) | frozen |

## Current status (16 December 2026)

- **The robot stands with a learned policy, but not every time.** On 9 December, the STAND-08 policy kept the robot standing for 20 s without support. Over the 11 trials of 9 and 16 December, the robot stood for more than 10 s in six, three of them while it was disturbed.
- **In simulation,** STAND-08 completes 94 of 96 planted holds of 30 s.
- **The main limits are in the hardware.** The Raspberry Pi 3B is too slow for 100 Hz, and the play in the cams and rods makes the real start pose uncertain.
- **The walking policies have only been tested in simulation.**

## Next steps

Before any new run, read the battery level from its management system on the Pi, fix the play in the cams, pushrods and Achilles rods, and give the IMU a rigid mount. Then replace the Pi 3B by a Raspberry Pi 5 (target 99 Hz), measure the robot against its twin with an inclinometer, add a hardware kill switch to the test stand, and record repeated trials of 20 s. The open gaps, and links to the next steps of the last journals, are in [`docs/sim2real/README.md`](https://github.com/Dash-organisation/dash-sim2real/blob/main/docs/sim2real/README.md).

## Contacts

- Robot, onboard stack, sim-to-real, mechanics: Tim
- RL training: Léo-Paul (`leorizkallah`)
- Previous version of the robot and its code: Nathann (`nathmo`)
