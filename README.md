# Autonomous Cargo Ship | Systems Design Study

A concept-level systems engineering project for an autonomous cargo vessel. This is a design study, not a deployed navigation system.

## Requirements and verification

The requirements workbook records 106 requirements: 32 at system level and 74 across the security, navigation, and radar subsystems. Each specifies one or more planned verification methods: inspection, analysis, test, or demonstration. These methods describe how to verify the design, not results from a completed test campaign.

## Architecture

The Modelio project includes a system internal block diagram and subsystem views for communications, software, navigation, power, security, and hull. It also includes use-case, activity, sequence, and state-machine diagrams. Start with the system internal block diagram and the navigation subsystem view.

## Schedule-risk analysis

A separate 1,000-trial Monte Carlo voyage simulation estimated a 34.3% chance of meeting the 96-hour arrival target in the modeled scenario. Median arrival was 98.4 hours; the 90th percentile was 106.5 hours. These are simulation outputs, not observed operational performance.

## Model archive

[Download the original Modelio project archive](model/Autonomous_Cargo_Ship.zip). The archive's configuration identifies Modelio 6.2 and SysML Architect 6.2. Keep the archive intact and try it in a fresh workspace with the matching version and module. Its configuration includes local paths from the original workspace, so it may require relinking model components on a different computer. Import on another computer has not been tested.

The archive is intended for this private repository. Review local paths and project contents before sharing it more widely.
