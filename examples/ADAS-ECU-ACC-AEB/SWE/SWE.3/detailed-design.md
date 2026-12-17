# Software detailed design — illustrative pseudocode
10 ms task: snapshot validated inputs; evaluate validity and timeouts; calculate ACC demand; evaluate threats; arbitrate; publish request and validity; record diagnostics. Use independent watchdog for missed deadlines.

TTC = range / closing speed only if finite positive range and closing speed >0. FCW threshold 2.5 s; AEB threshold 1.5 s; apply in-path filter. ACC headway target = 3 m + 2 s × ego speed (m/s). ACC request saturated to [-3,+2] m/s². AEB request nominal -6 m/s², prioritized over ACC. On fault, mark output invalid and request neutral; real actuator fallback is outside scope. Radar recovery requires 500 ms continuous valid data. Driver brake/cancel wins over ACC but does not define production AEB override policy.

Design review: overflow, invalid floating point, units conversion, simultaneous events, timebase wrap, stale cached data, reset races, calibration bounds, diagnostics debounce. No executable ECU implementation supplied.
