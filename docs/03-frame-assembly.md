# Frame assembly

The reference `m` build has its own booklet: **Frame Rev A**, design 0.4.0.

- `greenhouse/frame/Maag_Frame_Assembly_Instructions_RevA.pdf`, the booklet; to read it here
  first, [page by page](booklets/frame.md)
- `greenhouse/frame/FRAME_ASSEMBLY.md`, what changed and why, the steps in brief, the buy list
- `greenhouse/frame/cabinet.py`, the model every page is drawn from: `python cabinet.py` prints the cut
  list, the joints and every clearance check
- `greenhouse/frame/tpu_foot.py`, the printed feet (`--profile 4040`)

[![The whole cabinet from behind with the back panel off: the frame, three planted shelves, the lamps and the gantry's mast](renders/back.jpg)](renders/back.jpg)

*The finished `m` build from behind, with the back panel off: the 4040 frame, the three
shelves, the base bay, and the gantry in the corridor behind the trays.*

Other sizes from `design/solve.py` are not yet drawn: the booklet is the `m` build.
