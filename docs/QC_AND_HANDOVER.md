# QA and handover — recovery V0.1

## Initial historical recovery
- Reviewed previous project notes and distinguished original V5 claims from source that is actually present.
- Found no mounted original V5 ZIPs, dinosaur source layers or Godot build. The reconstructed engine cannot be approved as a faithful port.

## Browser prototype
- Action: built a standalone HTML Canvas world with Tavi player, Rumo companion, walking, jump, block, punch, fireball, hazards, camera and a portal.
- Likely defects to audit: foot sliding in time-driven gait, fall-cycle timing, mechanical limb fidelity, out-of-frame sprites, Rumo collision, player/hazard health depletion rate.
- Tests: GitHub commit acknowledged by connector; inspect fetched source next. Live graphical browser playback and automated physics tests are **not yet verified**.
- Limit: no original V5 asset likeness check, no four-direction sprites, no matching legacy engine measurements, no validated game collision harness.
- Approval: **RECOVERY PREVIEW ONLY**, not promotion to approved V5.

## Independent recovered video package (not committed here)
- Prior local recovery 240 frames / 24 fps / 960×540 / 10 s preview was ffprobe-validated.
- Its QA log reported a title-card crossing, jump leg stretch and Tavi/Rumo overlap, corrected in the follow-up render.
- Only sampled contact-sheet views were visually reviewed. Every intermediate frame, pivots, grounded feet, sound and gameplay physics are unverified.

## Required next QC gate
1. Retrieve exact original V5 rigs and source.
2. Run original-vs-recovered silhouette and keypoint comparison.
3. Inspect all locomotion contact frames and front/back/left/right transitions.
4. Run browser smoke test and replay deterministic inputs (jump, left-right, blocking, hazard, portal).
5. Only then promote a candidate to the approved baseline.

## Regression rules
Do not claim an MP4 validates gameplay, do not claim source descriptions prove sprites are recovered, and keep original approved content byte-for-byte.

## Review — 2026-11-30 (recovery branch)

- Inspected repository branches, recent commits, open issues/PRs, current source tree, manifests, provenance records, tests, and the latest GitHub Actions run.
- Latest reviewed main commit: adbbc265df8fdea12d0e71ef1d746864bed7045d (2026-11-23 00:18:48 UTC). At review time, main was the only existing branch; no open PRs were present.
- Open blocker: [issue #1](https://github.com/hikiro/Tavi-Rumo-Pixel-World/issues/1), original DINO Engine V5 rigs and Godot source. The manifest still says the original archive bytes are not in this repository and are local-only/not in Drive. No original assets were recovered in this review.
- Preserve user-approved DINO Engine V5 and its original dinosaur layered-sprite rig unchanged. The user rejected procedural rigging V0.2 and requested reference-point rigging. GBot and the MIT pixel-cutout project remain isolated engineering references only; Godot 4.7 is documented for those reference projects, not approved as a production-engine replacement.
- Provenance discrepancy recorded in docs/REVIEW_2026-11-30.md: issue/provenance archive names and paths do not exactly match the manifest. No filenames or hashes were changed without the actual local bytes.
- Latest CI evidence: [run 45088030818](https://github.com/hikiro/Tavi-Rumo-Pixel-World/actions/runs/45088030818) passed npm test: HTML source parse, 1,680 procedural pose frames, 1,925 contact samples, and vendor reference SHA/hierarchy/license checks. The output explicitly does not establish original source fidelity. CI does not test native Godot playback, live browser gameplay, or visual likeness.
- Documentation-only action: created branch recovery from adbbc265df8fdea12d0e71ef1d746864bed7045d, added the dated review record, and linked it here. No game code, artwork, rig, vendor source, or DINO V5 core was modified.
- Gate remains BLOCKED: obtain the authentic local archives, verify SHA-256, preserve unchanged under legacy/original-v5/, then perform original-versus-reconstruction visual and runtime tests. Keep issue #1 open and do not promote the preview or provisional rig.



## Post-commit validation

The documentation-only recovery commit 1a2660a64028e96970f3e5962d0c2a660c1fff43 triggered [GitHub Actions run 46326090200](https://github.com/hikiro/Tavi-Rumo-Pixel-World/actions/runs/46326090200). The run completed successfully on 2026-11-29 23:57:49 UTC. The source-check job ran npm test and reported: HTML source parse PASS; 1,680 procedural pose frames and 1,925 contact samples PASS (original source fidelity still not established); vendor reference SHA, 16-bone GBot hierarchy, eight cutout textures, finite pivots, and license checks PASS. No code or asset files were changed by the recovery review. This CI result validates repository checks only, not visual fidelity or native Godot/browser playback.
