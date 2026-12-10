<!-- PAI-SG-LINKS:BEGIN -->
## Project Links

- [Project Portal](https://statera-workshop.github.io/#repo-mot_tbd_ioutracker)
- [Statera Workshop Portal](https://statera-workshop.github.io/)
<!-- PAI-SG-LINKS:END -->

# MOT_TbD_IoUTracker

**IoU Tracker** - online multi-object tracking by detection on
KITTI-MOTS (box level, car / pedestrian).

- Paper: Bochinski et al., AVSS 2017; official code: `bochinski/iou-tracker`
- Principle: greedy frame-to-frame IoU linking of high-score detections, no motion model, no appearance
- Implementation: common/mot/trackers.py (`iou`)
- Verification: **Full verification** (MOT v1.2 protocol).

### Results (IoU Tracker, KITTI-MOTS val, full verification)

| run | HOTA | DetA | AssA | MOTA | IDF1 | IDSW | car HOTA | pedestrian HOTA | tracker ms | causal |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cascade_rcnn_reid | **0.473** | 0.518 | 0.446 | 0.562 | 0.529 | 279 | 0.648 | 0.297 | 0.06 | OK |
| libra_rcnn_reid | **0.470** | 0.518 | 0.442 | 0.553 | 0.531 | 362 | 0.656 | 0.285 | 0.06 | OK |
| dynamic_rcnn_reid | **0.437** | 0.484 | 0.408 | 0.531 | 0.505 | 335 | 0.615 | 0.259 | 0.06 | OK |
| faster_rcnn_reid | **0.434** | 0.478 | 0.414 | 0.518 | 0.493 | 365 | 0.641 | 0.228 | 0.06 | OK |
| atss_reid | **0.434** | 0.458 | 0.420 | 0.503 | 0.499 | 266 | 0.628 | 0.239 | 0.06 | OK |
| gfl_reid | **0.409** | 0.416 | 0.415 | 0.440 | 0.475 | 251 | 0.605 | 0.213 | 0.05 | OK |
| v6_reid | **0.399** | 0.400 | 0.404 | 0.446 | 0.468 | 260 | 0.594 | 0.203 | 0.07 | OK |
| rtmdet_reid | **0.396** | 0.368 | 0.429 | 0.410 | 0.472 | 213 | 0.599 | 0.193 | 0.06 | OK |
| tood_reid | **0.388** | 0.401 | 0.384 | 0.428 | 0.443 | 283 | 0.592 | 0.185 | 0.05 | OK |
| fcos_reid | **0.378** | 0.392 | 0.372 | 0.423 | 0.411 | 253 | 0.567 | 0.190 | 0.05 | OK |
| ppyoloe_reid | **0.371** | 0.383 | 0.365 | 0.412 | 0.419 | 283 | 0.606 | 0.136 | 0.05 | OK |
| x2_reid | **0.368** | 0.359 | 0.384 | 0.394 | 0.434 | 255 | 0.591 | 0.145 | 0.06 | OK |
| v9_reid | **0.366** | 0.337 | 0.400 | 0.361 | 0.420 | 205 | 0.569 | 0.163 | 0.05 | OK |
| retinanet_reid | **0.365** | 0.407 | 0.349 | 0.436 | 0.414 | 334 | 0.569 | 0.161 | 0.06 | OK |
| x_reid | **0.364** | 0.362 | 0.374 | 0.396 | 0.430 | 246 | 0.565 | 0.164 | 0.05 | OK |
| v10_reid | **0.358** | 0.347 | 0.373 | 0.380 | 0.421 | 230 | 0.564 | 0.151 | 0.05 | OK |
| v12_reid | **0.340** | 0.318 | 0.366 | 0.340 | 0.378 | 212 | 0.526 | 0.154 | 0.05 | OK |
| v8_reid | **0.336** | 0.323 | 0.355 | 0.348 | 0.382 | 256 | 0.556 | 0.116 | 0.05 | OK |
| v11_reid | **0.335** | 0.303 | 0.371 | 0.325 | 0.377 | 210 | 0.569 | 0.101 | 0.05 | OK |
| v26_reid | **0.311** | 0.294 | 0.332 | 0.331 | 0.379 | 195 | 0.545 | 0.077 | 0.05 | OK |
| v13_reid | **0.305** | 0.281 | 0.336 | 0.311 | 0.351 | 196 | 0.539 | 0.070 | 0.05 | OK |
| fairmot | **0.300** | 0.282 | 0.327 | 0.321 | 0.363 | 208 | 0.477 | 0.123 | 0.05 | OK |
| centernet_reid | **0.280** | 0.283 | 0.287 | 0.314 | 0.333 | 245 | 0.446 | 0.114 | 0.05 | OK |
| deformable_detr_reid | **0.260** | 0.343 | 0.201 | 0.364 | 0.288 | 403 | 0.377 | 0.143 | 0.05 | OK |
| ssd_reid | **0.237** | 0.220 | 0.260 | 0.243 | 0.275 | 120 | 0.468 | 0.006 | 0.04 | OK |
| v1_reid | **0.223** | 0.259 | 0.197 | 0.277 | 0.259 | 434 | 0.339 | 0.107 | 0.07 | OK |

Latency in this table: RTX 4090 server (CPU tracker time for tracking-by-detection); the v1.0 tables use an RTX 4070
Laptop GPU, so compare ms values only within one machine.

## Verification history

| date | code | step |
| --- | --- | --- |
| 2026-12-09 | v12_01 | v1.0 implementation, minimal run on 3 detectors, causality OK |
| 2026-12-10 | v12_18 | full results in `results/` (26 run(s)), causality check OK on every run |

Deviations from the official code: none beyond the `[Unified]` rules (class docstring).

## Precise verification (to do when the budget allows)

This repository was published after a minimal check. The full protocol of the MOT series:

```bash
MODE=full bash jobs/run_min.sh iou          # all 26 detector runs (v1.0 protocol), CPU only
python tools/mot/run_tracker.py --source kittimots --dets dets/<det>.npz --trackers iou --score-thr 0.5
python tools/mot/check_port.py iou --official <official clone> --seqs 100 --frames 300
```

Cost: CPU job (tracker only): about 6-12 h on 1 core for 26 detectors; a GPU (H100 or other) is not needed. Latency for the v1.0 tables: re-time on the RTX 4070 Laptop GPU reference machine.
After the full run, rebuild this repository with `tools/mot/build_repo_v12.py` (the README switches to
"full verification" automatically when the full results are present).

## Protocol (all MOT_* repositories)

- Online / causal only: the output of frame t must not change when later frames are removed (checked on every run).
- Detectors (tracking-by-detection): 1216 x 384 input, trained from scratch on KITTI-MOTS train (12 sequences),
  30 epochs, Adam 1e-4, effective batch 8, seed 777 (*Physical AI Object Detection* series).
- Metrics: HOTA / DetA / AssA (TrackEval pinned at 12c8791, car / pedestrian mean), MOTA, IDF1, IDSW.
- Official default parameters; frame-based values given for 30 fps are scaled to 10 fps (`[Unified]`).

## Data: KITTI-MOTS (box level, val = 9 sequences, 2,981 frames)

KITTI tracking images (21 training sequences) with instance / track annotations; boxes = tight boxes of the masks,
classes car and pedestrian, ignore regions (id 10000) neither rewarded nor penalised. The annotations are taken from
the **KITTI-STEP** panoptic maps (same sequences and split, car / person instances merged from KITTI-MOTS; frames,
track counts and pedestrian masks match the KITTI-MOTS paper, car masks differ by 39 of 26,899).

```bash
bash tools/mot/get_kitti_mots.sh            # KITTI tracking images + annotations (KITTI-STEP fallback)
python tools/mot/kittimots_to_voc.py        # VOC-layout copy with tracks + count report
UNIFIED_IMAGE_DATASET=kittimots python tools/mot/count_loader.py     # counts as the loaders read them
```

**Licence of the data and of every trained weight here: KITTI / KITTI-MOTS / KITTI-STEP are CC BY-NC-SA 3.0
(non-commercial).**

## Usage

```bash
pip install -r requirements.txt
pip install "git+https://github.com/JonathonLuiten/TrackEval.git@12c8791b303e0a0b50f753af204249e622d0281a"
python tools/mot/run_tracker.py --source kittimots --dets dets/cascade_rcnn_reid.npz --trackers iou --causal
# detections (+ ReID features): Release of Statera-Workshop/MOT_Detectors_KITTIMOTS -> dets/
bash jobs/run_min.sh iou           # the minimal verification of this repository
```

`jobs/*.sh` are the server scripts of the runs (comments in Korean; paths below `$MOT_ROOT`).

## Files

```
common/mot/               trackers (trackers.py v1.0, trackers_v12.py v1.2), core, evaluation, ReID
tools/mot/run_tracker.py  run / time / evaluate trackers on saved detections (+ causality check)
tools/mot/check_port.py
jobs/run_min.sh
results/                  evaluation JSON of this repository
THIRD_PARTY.md            sources and licences
```

## Global Collaboration

Hills Robotics is currently participating in multiple projects in Korea and internationally.

We are actively interested in building relationships with organizations that can complement our technology with global sales networks, distribution channels, system integration capabilities, manufacturing ecosystems, AI infrastructure, robotics technologies, research capabilities, or strategic investment.

Several technology and business collaborations are already underway. Some partners, projects, system architectures, and commercial programs cannot be publicly disclosed because they are subject to confidentiality and business agreements.

We believe that the emerging Physical AI ecosystem cannot be built by a single company.
It requires a global network connecting robotics companies, AI researchers, semiconductor and computing companies, sensor manufacturers, software developers, universities, system integrators, industrial customers, investors, and global distribution partners.

We have now begun our serious exploration of the Physical AI frontier, and we welcome connections with people and organizations who want to build this ecosystem together.

## Research, Contribution, and Donation

The repositories of the Statera Working Group are intended to contribute to the broader technical discussion around Physical AI.

Researchers, engineers, developers, companies, universities, and independent contributors interested in these subjects are welcome to connect with us.

If you would like to collaborate on Physical AI or autonomous robotics, participate in research or technology development, discuss international business cooperation, propose technology or platform integration, contribute technical knowledge, or support this GitHub knowledge initiative through sponsorship or donation, please contact us.

## Contact

**Richard Minsoo Go**
Head of AI, Hills Robotics
Statera Working Group

Personal / Research Contact:
[gominsoo888@gmail.com](mailto:gominsoo888@gmail.com)

Hills Robotics / Business Contact:
[minsoo.go@hillslogis.com](mailto:minsoo.go@hillslogis.com)

Hills Robotics:
https://hillslogis.com/

For inquiries regarding next-generation outdoor autonomous robotic platforms, Physical AI Spider Grid, Intelligence Cabinet, Edge AI, or On-Premise AI architectures that are not yet publicly presented on the company website, please contact us directly.
