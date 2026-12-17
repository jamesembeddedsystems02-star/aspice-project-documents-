# ADAS ECU — ACC and AEB example v1.0.0

Training example using Automotive SPICE 4.1 process identifiers. Separate from the untouched reusable templates. All thresholds, messages, DTCs and interfaces are invented for this example, not OEM or regulatory specifications. No real ECU tests, safety validation, regulatory approval or assessment performed.

Scope: longitudinal ACC, forward collision warning (FCW), AEB, radar validity, driver overrides, actuator arbitration and diagnostics. Exclude steering, production perception, camera fusion and real road operation. System under test is an illustrative controller, with an idealized plant for scenario TC-20. Safety concept, HARA, TARA and vehicle homologation remain external dependencies.

Read 00_Project/project-plan.md, then SYS, SWE, VAL, SUP and MAN. All test verdicts are NOT RUN; no fabricated evidence. Internal structural validation only. See 90_Assessment/validation-report.md and 99_Release/release-notes.md.
