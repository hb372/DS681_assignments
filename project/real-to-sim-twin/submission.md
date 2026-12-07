# Real-to-sim twin: decorative book

**Object:** `decorative_book`, a book-shaped container with a yarn-like texture made of one non-metal material: 0.402 kg, 210.2 × 137.2 × 50.8 mm by ruler.

**Drive project folder (view-only):** https://drive.google.com/drive/folders/1DXTnm81jltpEfklIL8AmWdp4InheFeLx?usp=sharing (`My Drive/real-to-sim-twin/`; the project is the `decorative_book/` folder inside it)

**Fallbacks:** none. Stages 1 to 6 and 4b all ran on my own capture and passed their checks.

## Files in this directory

| File | What it is |
|---|---|
| `01_capture_and_poses.ipynb` … `06_export_and_qa.ipynb`, `04b_inverse_rendering.ipynb` | The seven stage notebooks, executed on my object, outputs saved, answers in the answer cells |
| `scorecard_appearance.json`, `scorecard_behavior.json` | The two scorecards from `stage6/` |
| `submission.md` | This file |

The merged recording (`stage6/pipeline.rrd`, 99.9 MB), the USD asset (`stage6/asset/`, 8.2 MB), the video, the frames (held-out frames listed in `stage1/heldout.txt`) and the second-light photo are in the Drive folder.

## Notes for the graders

- **`rrd/stage4.rrd` was rebuilt on Dec 6.** Stage 4 logged normally on Dec 3, but on Dec 6 the file was only 5 KB. The stage 4 setup cell starts a new, empty log, so it was most likely run again on its own after the stage had finished. I rebuilt the log in a scratch copy of the stage 4 notebook from the saved `stage4/mesh_uv.obj` and `base_color.png`, plus the Marigold-IID views, without writing anything to `stage4/`. The `mesh_uv.obj` hash recorded by stage 4b therefore still matches. I then re-ran stage 6 so that `pipeline.rrd` includes stage 4.
- **Stage 5 decomposition.** With the provided 32-piece cap, the union of the convex pieces stayed about 25% above the mesh volume at every threshold. I ran CoACD with a cap of 64 pieces and a 0.02 threshold instead, which reached +9.7%. The details are in the stage 5 notebook, Question 1.
- **Stage 6 second light.** The standing book hides most of the board in the second-light photo (5 ChArUco corners, 8 needed). The second-light cell therefore fits that photo's camera to the 8 visible ArUco markers. I measured the lamp with a ruler from the book's top corner rather than from the board's origin, so a cell in stage 6 converts that measurement into the board frame and writes `capture/second_light.json`. Both changes are explained in the notebook.
- **AI use.** Gemini and a Copilot AI assistant in VS Code were used to review the notebooks, debug the stage 4 log and the second-light camera, and edit and format answers and this file. The disclaimer at the end of each notebook says the same.

## Measured object against its twin

| Quantity | My object | Twin | From |
|---|---|---|---|
| Mass | 0.402 kg (kitchen scale) | 0.402 kg in the asset and the simulator | stage 5 |
| Dimensions | 50.8 × 137.2 × 210.2 mm | 58.0 × 140.8 × 209.7 mm (+14.2%, +2.7%, −0.2%) | stage 3 mesh |
| Slide angle | 18.6° (5 readings, spread 2.2°), μ = 0.337 | 19° in Newton (1° steps) | stage 5, stage 6 |
| Balance point | 104.1 mm from the top end | 104.3 mm (+0.2 mm), uniform density | stage 5 |
| Drop | n/a | comes to rest (0.84 mm/s) | stage 6 |

Appearance on the 14 held-out frames, masked PSNR / LPIPS: 3DGS splat 22.93 dB / 0.147; textured mesh 12.94 / 0.318 unlit and 16.51 / 0.318 gain-matched; stage 4b refined maps 17.76 / 0.278 gain-matched and 18.13 / 0.258 relit. Under the second lamp (at [0.756, 0.93, 0.533] m): bake 11.04 dB / 0.397, refined maps 14.49 dB / 0.390.

## Shortfalls

**1. The book is too thick and its walls are dented (stage 3, geometry).** The mesh's oriented box is 58.0 mm thick against 50.8 mm by ruler (+14.2%). Its length (−0.2%) and width (+2.7%) agree with the ruler, so this is not a stage 1 scale error, which would change all three sides by one factor. Stage 3's check found 51.0% of its test rays crossing the surface more than twice (the reference carton: 4.3%). The mesh encloses 1199 mL, against 1465 mL for the box of my ruler measurements. These are most likely dents and pockets that TSDF fusion kept where neighboring views shared a too-deep depth, probably on the dark cloth covers and the page edges. Everything downstream inherits them. Stage 5's volume, density (335 kg/m³) and inertia come from the dented shape. CoACD needed 64 pieces to keep the colliders within +9.7% of the mesh volume. In stage 4, 32.1% of the chart texels were unobservable (reference: 10.2%).

**2. The colors still carry the light of my room (stage 4, materials).** On the held-out frames, the mesh with the baked base color reaches 16.51 dB / LPIPS 0.318 even after a per-frame exposure gain, against 22.93 dB / 0.147 for the splat, a 6.4 dB gap. Marigold-IID's albedo is about 2.4 times brighter than the photos in linear luminance (implied shading, median 0.42). It also gave the matte cloth a mean metallic of 0.36, which the export sets to 0. Stage 4b's inverse rendering closes part of the gap (17.76 dB gain-matched, 18.13 dB relit), but its maps are not exported. Under the second lamp the baked albedo scores 11.04 dB (refined maps 14.49 dB). The fitted lamp strength there is 0 (the least-squares value was negative): an overhead room light dominates that photo, and the test models one lamp plus uniform ambient light. So this photo does not show that the twin relights correctly.

**3. The mass is probably in the wrong place inside (stage 5, physics).** The uniform-density model gives 335 kg/m³ (274 kg/m³ over my ruler box), far below solid paper and board, which fits what the object is: a hollow, book-shaped container whose mass sits in its covers and walls. A thin-walled box of the same mass and size has larger principal moments than a solid one (5/3 as large for a cube), so the exported inertia (principal moments 676, 1481 and 1957 × 10⁻⁶ kg m²) is likely too small. The balance check cannot see this. The measured and predicted balance points agree within 0.2 mm, because a hollow box with symmetric walls balances where a solid one does. The slide angle cannot see it either: 19° simulated against 18.6° real, and tan θ = μ does not depend on the mass distribution.
