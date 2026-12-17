# RAP Skylane | 182T & T182T for X-Plane 12

**Beta 1 · Source only · Simulation use only**

RAP Skylane brings a normally aspirated 182T and a turbocharged T182T to X-Plane 12 for simulator proficiency and search-and-rescue crew practice. Build both variants from your own stock X-Plane installation. This is an independent project, not an approved flight training device or a source of real-world aircraft performance data.

## AI-generated implementation, simulator-flown and tested

I directed the project, and AI generated the project-specific implementation. My “100% AI-generated” description refers to that implementation, not the aircraft assets supplied by X-Plane, the FlightGear exterior, or the separate observer kit. I defined the scenarios, reviewed the results, and kept the unresolved findings in the report. The documented flights ran in X-Plane through automated controls; that is not evidence that a language model flew the aircraft or that a real aircraft was flown.

## Features

- **Two variants:** normally aspirated 182T and turbocharged T182T, with distinct engine and flight model settings.
- **Garmin-style G1000 panels:** native X-Plane X1000 pages with cockpit controls for throttle, propeller, mixture, cowl flaps, and trim.
- **Observer station:** simulated radio/audio controls and direction-finding audio from a separately configured CAP V-SAR exercise; voice transmission is outside this build.
- **Cockpit and exterior:** locally converted FlightGear exterior; animated doors and controls; a separately built interior engine sound layer and turbo spool sound.
- **Turbo systems:** simulated oxygen controls and estimated temperatures, not validated aircraft indications.
- **Reproducible local build:** pinned donor inputs, cockpit compatibility checks, fresh destinations, and separate verification for each generated variant.

## Test evidence

The December 14, 2026 records cover X-Plane 12.4.4 on Linux: automated arrivals for both variants, low-speed and yaw-response samples, a turbo ground sweep, and audio plugin startup. Neither recorded arrival returned to airborne status during rollout. The low-speed runs do **not** establish a coordinated stall break or prove real-world stall speeds. Final sound balance and native Windows simulator flights remain unverified. During the source release review, the geometry and mission checks passed again against both pre-existing Linux smoke builds; the sanitized checkout was not re-flown.

- [Build instructions and test notes](docs/C182T_RAP_BETA1.md)
- [Recorded low-speed event samples](docs/C182T_RAP_BETA1.csv)
- [Source and asset notices](NOTICE)

No aircraft package, installer, bundled plugin, vendor manual, screenshots, raw logs, or third-party mesh or texture files are shipped here. Do not redistribute the aircraft created from your licensed X-Plane installation.
