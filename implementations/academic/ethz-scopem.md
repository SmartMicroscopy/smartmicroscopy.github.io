# SmartMic: Agent-coded smart microscopy on a commercial ZEISS system
**Michael Stebler**, ScopeM – Scientific Center for Optical and Electron Microscopy, ETH Zurich

## Specific Focus and scientific questions asked
ScopeM is the microscopy core facility of ETH Zurich. Many facility users have questions that need smart microscopy (find the rare object, then image only that object at high resolution), but each question is usually a one-off: one user, one sample type, one run. Building a feedback pipeline used to need three skills at once: coding, live image analysis, and remote control of closed vendor software. That cost made custom smart-microscopy experiments impractical as a routine facility service.

SmartMic asks whether an AI coding agent can take over the development work, so that a facility can go from a user's question to an unattended, reviewed smart-microscopy run with a few hours of active development work, on a commercial microscope.

:::{div} figure-like

![SmartMic overview](./ethz-scopem/fig_01.svg)

**Fig. 1: How SmartMic fits between the user, the AI coding agent, ZEN and the microscope.** The user sets up base experiments in the ZEN GUI and describes the experiment; the agent writes the experiment script and image analysis using SmartMic and its documentation; the user reviews the code and tests it on the microscope before any unattended run.
:::

## Key findings and innovations
- **The agent is the developer, not the runtime.** The agent writes ordinary, deterministic Python scripts and the image analysis. A person reviews the code and tests it on the microscope before any unattended run. Nothing is decided by a language model during acquisition.
- **A guard layer between agent and hardware.** The raw ZEN-API is low-level, and mistakes are physical (crashed objective, broken immersion, bleached sample). SmartMic range-checks every argument before a hardware call, guards stage and focus moves, confirms arrival, puts a time limit on every call, and raises instead of returning values a script could ignore.
- **Documentation written for the agent.** The repository ships the hardware and ZEN quirks and the safety rules as files the agent reads before writing code.
- **Results.** Three unattended applications on a ZEISS Celldiscoverer 7. No run failed because of SmartMic; one run stopped when the DefiniteFocus hardware could no longer be initialised, and SmartMic ended it in a controlled way:

| Application | Pipeline | Setup | Imaging | Imaged |
|---|---|---|---|---|
| Spheroid scan (flat-bottom 96-well) | 5× widefield overview → 20× fast z-stack, bounding-box fit → 20× confocal z-stack of the box | ~8 h active (46 h elapsed) | 26 h (3 runs, 2 plates) | 69 spheroids in 87 wells |
| Single-cell Airyscan (8-well slides) | 5× overview, pick nuclei → recentre at 40× → short confocal stack, find mid-plane → one Airyscan plane per cell | 2 h | 30 h | 2000+ cells |
| U-bottom spheroid scan (96-well U-bottom) | focus from 2.5× brightfield z-sweep → find spheroid → 10× fast LSM stack, box fit → 10× LSM of the box | 5 h | 42 h | 170+ spheroids |

"Setup" is the active development time from idea to a running pipeline; for the spheroid scan, the elapsed time is given in brackets.

For the spheroid scan, the first agent-written file and the first complete run on one well were 46 h apart, with about 8 h of active work; the first plate-scale run followed 7 days after the start. Before production, 23 test runs were logged. The project-specific code is 574 lines for acquisition and 1,056 lines for in-loop analysis, on top of the SmartMic library (2,418 lines in 11 modules).

## Methodology and implementation details
SmartMic is a Python wrapper around the ZEISS ZEN gRPC API (ZEN-API). Its synchronous entry point exposes short calls for stage, focus (DefiniteFocus, software autofocus), objectives and optovar, experiments, and tray load/eject. Base experiments (channels, lasers, detectors) are set up by hand in the ZEN GUI; SmartMic only changes what a run needs (positions, tile regions, z-range). Where the ZEN-API does not yet reach a setting, SmartMic edits the ZEN experiment file (`.czexp`) and refuses files that would be unrunnable or unsafe. This is a stopgap: `.czexp` is an internal ZEISS format that is not meant to be modified, so SmartMic moves each setting to the API as ZEISS makes it available. Positions, z-stack range and saving and running experiments are covered by newer ZEN-API versions and will move first. The functions still missing (among them the LSM scan field and speed, editing tile regions, the z-stack reference mode, the focus strategy, and validating an experiment before it runs) are listed in an [open exchange with ZEISS](https://github.com/Mike587/SmartMic/issues/1).

Image analysis lives in separate repositories with their own environments and is called per position, returning targets as stage coordinates. Each run writes a log, one record per position (so a rerun continues where it stopped), and a version record with the SmartMic commit, the ZEN, gateway and `zen_api` versions, and the commits of the project and analysis code. Tests run in two tiers: offline unit tests against a fake microscope, and opt-in hardware tests on the live system.

A complete reference project (overview → nuclei detection → confocal z-stacks of selected nuclei on a 384-well plate) is included and runs as an offline dry run. Code: https://github.com/Mike587/SmartMic

## Contributions to Interoperability
SmartMic builds on a vendor API rather than custom drivers, so its main contribution is a record of what a smart-microscopy layer needs from a commercial system: which functions are reachable through the API, which are not (and need workarounds such as editing experiment files), and which hardware behaviours a safe controller must handle (immersion, parfocality and parcentricity offsets, focus-device faults). These cases are useful input for a vendor-neutral specification of smart-microscopy functions.

SmartMic also separates a small set of guarded device calls from the agent-written experiment logic. A next step towards portable experiments is to describe the acquisitions in a standardised, vendor-neutral format such as [useq-schema](https://pymmcore-plus.github.io/useq-schema/), so that the same experiment could run on other systems that support it.

## Limitations
- So far tested on one microscope (ZEISS Celldiscoverer 7) and one ZEN version (3.13); some safety constants are specific to this setup. SmartMic uses the vendor-wide ZEN-API and is being developed towards all ZEN (blue)-controlled microscopes.
- ZEN and the ZEN-API gateway need Windows on the microscope PC. SmartMic talks to them over gRPC, so it can also run on another computer, e.g. under Linux, and control the microscope over the network; the provided environment currently targets Windows.
- Base acquisition settings are made by hand in ZEN; SmartMic does not create them from scratch.
- SmartMic has no numbered releases yet, so its functions may still change; each run records the exact SmartMic commit it used.
- Most code is written by an AI agent under human direction; review and testing on the microscope remain essential.
- Not a ZEISS product and not endorsed by Carl Zeiss AG.
