# Ming

Zing's sister robot. It has the same body, wheels, electronics and wiring as Zing, but its arm tips are sockets where Zing's are tongues, so the two can lock into Mingle.

- `ming_design.FCMacro` sets `ROBOT = "ming"` and runs `zing_design.FCMacro` from the zing repo, which is the single source of truth for the body. Fix body issues there, not here.
- Outputs: `ming.FCStd`, `ming_report.txt`, `ming_*.png`, `sim/ming.xml`, `sim/links_ming.csv`, `sim/meshes_ming/`.
- Lock details: `zing/docs/zing-ming-lock.md`.
