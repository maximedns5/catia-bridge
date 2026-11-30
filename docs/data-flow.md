# How a model travels from build123d to CATIA

A build123d model is traced into a feature tree (version 1, plain JSON) on the
app's side. The tree reaches the Windows PC that runs CATIA, where
`catia_mcp.tree` replays it as native, editable features. Each feature is
measured against the build123d reference, and a report goes back to the app.
The tree is data only: no code from the app is run.

A visual version of this page (in French) is in [data-flow.html](data-flow.html):
open it in a browser.

```mermaid
flowchart TB
  subgraph APP["App (hosted, build123d)"]
    A1["build123d model<br/>Python script"] --> A2["Feature tree v1<br/>neutral JSON, world coordinates<br/>(+ STEP for assemblies)"]
  end
  subgraph LINK["Link app ↔ PC (PR #12, not merged yet)"]
    L1["long-poll GET /api/catia-link/device/next<br/>job catia/build_tree"]
  end
  subgraph PC["Windows PC: catia_mcp.tree"]
    P1["Expected properties<br/>tree/reference.py"]
    P2["Connect and probe<br/>connection.py, com_guard.py, capabilities.py"]
    P3{"Preflight<br/>tree/preflight.py"}
    P4["Report<br/>tree_report.json"]
  end
  subgraph CATIA["CATIA V5 or 3DEXPERIENCE, through COM"]
    C1["Native build<br/>tree/builder.py: Sketches.Add, AddNewPad,<br/>AddNewHoleFromSketch..."]
    C2{"Check per feature<br/>volume and centre of gravity"}
    C3["Editability<br/>first Pad +1 mm, volume moves, restored"]
    C4["Optional: properties, assembly,<br/>drawings, clashes"]
  end
  A2 --> L1
  L1 --> P1
  A2 -. "or: python -m catia_mcp.tree build TREE.json" .-> P1
  P1 --> P2 --> P3
  P3 -- "unsupported feature: whole tree refused" --> P4
  P3 -- ok --> C1 --> C2
  C2 -- "mismatch: flipped once, else stop" --> P4
  C2 -- ok --> C3 --> C4 --> P4
  P4 -. "POST /device/result" .-> A2
```

## The steps

| Step | Where | What happens | Code |
|---|---|---|---|
| Model | App | A Python script describes the part (`BuildPart`, `Box`, `Hole`...) | |
| Feature tree | App | Traced into JSON: `sketch`, `extrude`, `hole`, `fillet`...; a STEP file of the same model comes along for assemblies | [feature-tree.md](feature-tree.md) |
| Transport | Link | The PC calls out: long-poll `GET /api/catia-link/device/next`, job `catia/build_tree`. Locally: `python -m catia_mcp.tree build TREE.json` | PR #12 |
| Expected properties | PC | build123d computes each body's volume, area and centre of gravity, after every feature | `tree/reference.py` |
| Connect and probe | PC → CATIA | Attaches to the running CATIA, never starts one. Every call runs on one guarded `ComWorker`: a modal dialog gives `BLOCKED_BY_DIALOG` instead of a hang. Then the capability probe | `connection.py`, `com_guard.py`, `capabilities.py` |
| Preflight | PC | One unsupported feature, or one this installation cannot do, refuses the whole tree, with the reasons | `tree/preflight.py` |
| Native build | CATIA | `TreeBuilder` turns each feature into COM calls. Human style: Pads and Pockets straight into the body, dimensions as parameters and formulas | `tree/builder.py` |
| Check per feature | CATIA ↔ PC | Volume and centre of gravity measured in CATIA against the expected ones. A feature built the wrong way is flipped once, else the build stops | `tree/builder.py` |
| Editability | CATIA | The first Pad is lengthened by 1 mm, the volume must move, then it is restored | `tree/builder.py` |
| Optional | CATIA | Materials and properties, assembly, constraints, drawings, clashes (`--assembly`, `--drawing`, `--clashes`) | `tree/__main__.py` |
| Report | PC → Link → App | `tree_report.json`: `success`, `native_history`, `editable`, `parts_detail` (CATIA and build123d volumes), `error` (part, feature, message); sent back on `/device/result` | `tree/__main__.py` |

## What travels

Out: a version 1 feature tree, and a STEP file for assemblies. Back: a JSON
report. The CATIA geometry stays on the PC and nothing is saved: each built
part stays open in its own window.

## Where it can stop

- Preflight: an unsupported feature refuses the whole tree.
- A CATIA dialog: the session is blocked until it is closed.
- A volume that differs after a feature: an error naming the part and the feature.
- The build budget: 170 s by default (`--deadline`).

## Validation status

The first slices ran live on 3DEXPERIENCE R428 SP6. The second slices (Part
Design, GSD, drafting), the CATIA V5 routes and the app link have only run
against the test fakes. See [coverage.md](coverage.md) and
[live-testing.md](live-testing.md).
