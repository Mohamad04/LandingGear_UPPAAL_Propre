# Working on the UPPAAL landing gear model

## Project goal

Complete the landing gear case study in UPPAAL. Model the hydraulic equipment, digital control, and health monitoring described in the PDF, then verify every requirement in Section 5 against the integrated model. Follow the scope defined by the PDF.

Use the PDF's sections and requirement IDs to track implementation and verification coverage. Record any modeling abstraction and its effect on the requirements it supports.

## References

1. Use [the Boniol–Wiels case study](references/landing_system.pdf) for system behavior and requirements.
2. Use [the AnalogSwitch slides](LGS_AnalogSwitch.pptx) for the switch's UPPAAL representation.
3. Use [the ENSTA GitHub model and trace](https://github.com/LBF38/ensta_landing_system) as an example of the nominal sequence.

When a reference and the local model disagree, identify the relevant PDF section or figure and document the modeling assumption.

## XML and diagrams

- Edit the models under `modeles/` directly for UPPAAL 5.0.0. Declare templates before `<system>` and keep verification queries embedded in the XML.
- Edit UPPAAL diagrams when needed for readability or to accommodate model changes. Adjust state positions, label positions, and transition bends as needed. For layout-only edits, preserve the automaton's behavior.
- Compile each changed model with the installed `verifyta.exe`. To view external XML edits in UPPAAL, save any pending editor changes before the file is edited, then reopen the updated file from disk.

## Units and interfaces

- One UPPAAL time unit represents 0.1 s. The existing model uses 360 for full normalized pressure and positions from 0 to 240.
- Keep existing command and sensor names where practical.
- Check that timing guards enforce the required minimum or maximum. An invariant such as `x <= 12` alone still allows an early exit.

## Implementation order

- Treat models `00`–`05` as historical diagnostic stages. Consult them when they help explain or diagnose behavior. The project deliverable is the integrated model, and the diagnostic files are optional references.
- Use `06_Cylindres_Front_Leger.xml` as the initial integration model. Place `GearCylinder` before `<system>` to restore compilation, then demonstrate a complete `UP` retraction followed by a `DOWN` extension. Expand the integrated model to all three landing sets for the full case study.
- Drive the controller from the handle and sensors. Model electrical orders and let the existing hydraulic templates produce motion and sensor changes.
- Check the door and gear interlocks, the shock-absorber condition for retraction, and the PDF's command delays. Cover pilot reversals and failure monitoring after the nominal sequence works.

## Verification

- Record the model, query, and result. Use `E<>` for reachability, `A[]` for invariants, and a timed check for deadline requirements such as R11 and R12.
- Check that the normal-mode assumptions and fault scenarios used by the queries are reachable. Mark cancelled or resource-limited runs as inconclusive.
- A trace demonstrates one execution. A successful compile establishes that the verifier can load the model. Report each separately from verification results.
- Track current compile errors and pending verification results in [README.md](README.md) as the project progresses.
