# Project definition
Project ADAS-DEMO-001; baseline EXAMPLE-1.0.0; status illustrative draft; owner/reviewer/approver unassigned.

## Scope and assumptions
12 V ECU, radar object list and vehicle speed supplied by simulated CAN; actuator command and feedback modeled. Control loop 10 ms, radar period 20 ms, monotonic clock. Flat straight road, single target, nominal grip and idealized vehicle plant. AEB is a mitigation feature, not a guarantee of collision avoidance. Driver remains responsible. No real vehicle commands.

## Lifecycle
Gate G1 stakeholder/system requirements; G2 architecture and software requirements; G3 implementation/unit verification; G4 integration; G5 system verification and validation; G6 release review. Exit requires reviewed baseline, trace consistency, disposition of defects and actual evidence. None approved.

## Roles
Project lead, system engineer, software architect, developer, independent verifier, QA, CM, safety and cybersecurity representatives. Assign named people before real use.

## Configuration
Use example version, source SHA, scenario version, plant version, calibration version and test environment ID in every run. Freeze baseline before execution.
