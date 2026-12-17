# System architecture
Illustrative interfaces only.

```mermaid
flowchart LR
 Radar --> ECU
 Driver --> ECU
 VehicleSpeed --> ECU
 ECU --> BrakeActuator
 ECU --> Powertrain
 BrakeActuator --> ECU
 ECU --> DiagnosticTester
```
Radar: range m, relative speed m/s, lateral position m, validity, timestamp. Driver: enable/cancel/brake, set speed km/h. ECU outputs: requested acceleration m/s², validity, mode, FCW. Feedback: actuator status and timestamp. All units, range limits and timeout semantics must be configured consistently; no physical CAN IDs assumed.

State: Init → Standby → ACC Active → Standby on cancel/brake/fault; AEB independent of ACC state but requires valid inputs. Fault suppresses availability and prevents auto-reactivation. Functional safety allocation and actuator fallback require separate safety analysis.
