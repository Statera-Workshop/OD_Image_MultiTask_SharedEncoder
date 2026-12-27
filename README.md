# OD_Image_MultiTask_SharedEncoder

**Phase 2 item `Shared_Visual_Encoder` - S-verification (works + converges on simple data) on FashionLetters36**

Part of the Physical AI Spider Grid (PAI-SG) Phase 2 series of the Statera Working Group. This repository is at the **S level**: one setting, no tuning, seed 777 (other seeds where listed). It shows that the method runs and converges on the controlled data named above; it is not a benchmark, and differences smaller than the seed spread below are not evidence. The detailed verification (D) is added later.

## Status

| item | function (Taxonomy v0.8) | learning paradigm | evidence_level | S verdict (seed 777) | value |
|---|---|---|---|---|---|
| Shared_Visual_Encoder | M01 perception.detection (+ segmentation) | supervised (multi-task) | from_scratch | pass | 0.627 mean over 12 seeds (range 0.596 - 0.678) |

## Method

One ResNet-18 + deconvolution trunk feeds the CenterNet heads and a 37-class segmentation head (one encoder pass, two tasks). Geometric jitter off so the masks stay aligned.

Paper: Multi-task shared trunk (e.g. Kokkinos, UberNet, CVPR 2017, arXiv:1609.02132)

## Results (FL36 test, 1,024 images)

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| p2x_shared | 777 | pass | mAP50_FL36_36cls | 0.678 | 7.903 -> 0.588 | 0.89 | miou37=0.418, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s778 | 778 | pass | mAP50_FL36_36cls | 0.665 | 8.375 -> 0.589 | 0.93 | miou37=0.410, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s779 | 779 | pass | mAP50_FL36_36cls | 0.648 | 8.631 -> 0.618 | 0.93 | miou37=0.349, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s780 | 780 | pass | mAP50_FL36_36cls | 0.625 | 8.066 -> 0.619 | 0.93 | miou37=0.388, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s781 | 781 | pass | mAP50_FL36_36cls | 0.620 | 8.555 -> 0.613 | 0.92 | miou37=0.331, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s782 | 782 | pass | mAP50_FL36_36cls | 0.637 | 8.280 -> 0.626 | 0.92 | miou37=0.363, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s783 | 783 | pass | mAP50_FL36_36cls | 0.605 | 8.781 -> 0.640 | 0.92 | miou37=0.302, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s784 | 784 | pass | mAP50_FL36_36cls | 0.596 | 9.331 -> 0.667 | 0.92 | miou37=0.334, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s785 | 785 | pass | mAP50_FL36_36cls | 0.621 | 8.232 -> 0.639 | 0.93 | miou37=0.369, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s786 | 786 | pass | mAP50_FL36_36cls | 0.605 | 8.207 -> 0.638 | 0.92 | miou37=0.330, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s787 | 787 | pass | mAP50_FL36_36cls | 0.611 | 8.308 -> 0.664 | 0.93 | miou37=0.377, peak_vram_gb=1.080, params=14473886 |
| p2x_shared_s788 | 788 | pass | mAP50_FL36_36cls | 0.611 | 7.895 -> 0.652 | 0.92 | miou37=0.365, peak_vram_gb=1.080, params=14473886 |

Reference - detector alone:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| base_fp32 | 777 | pass | mAP50_FL36_36cls | 0.578 | 7.828 -> 0.908 | 0.83 | sec_per_epoch=98.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s778 | 778 | pass | mAP50_FL36_36cls | 0.607 | 7.858 -> 0.893 | 0.83 | sec_per_epoch=98.800, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s779 | 779 | pass | mAP50_FL36_36cls | 0.587 | 7.513 -> 0.915 | 0.81 | sec_per_epoch=97.000, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s780 | 780 | pass | mAP50_FL36_36cls | 0.591 | 7.302 -> 0.915 | 0.86 | sec_per_epoch=102.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s781 | 781 | pass | mAP50_FL36_36cls | 0.640 | 7.760 -> 0.852 | 0.86 | sec_per_epoch=102.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s782 | 782 | pass | mAP50_FL36_36cls | 0.568 | 7.293 -> 0.925 | 0.84 | sec_per_epoch=100.500, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s783 | 783 | pass | mAP50_FL36_36cls | 0.601 | 7.605 -> 0.879 | 0.84 | sec_per_epoch=100.400, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s784 | 784 | pass | mAP50_FL36_36cls | 0.605 | 8.330 -> 0.880 | 0.85 | sec_per_epoch=100.900, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s785 | 785 | pass | mAP50_FL36_36cls | 0.450 | 7.577 -> 1.039 | 0.87 | sec_per_epoch=103.300, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s786 | 786 | pass | mAP50_FL36_36cls | 0.610 | 7.803 -> 0.861 | 0.86 | sec_per_epoch=102.300, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s787 | 787 | pass | mAP50_FL36_36cls | 0.588 | 7.635 -> 0.921 | 0.85 | sec_per_epoch=101.900, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s788 | 788 | pass | mAP50_FL36_36cls | 0.588 | 7.967 -> 0.929 | 0.86 | sec_per_epoch=102.000, peak_vram_gb=0.840, params=14434489 |

Reference - Fast-SCNN alone:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| seg_fastscnn | 777 | pass | mIoU37_FL36Seg | 0.712 | 0.331 -> 0.082 | 0.58 | miou36_objects=0.704, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s778 | 778 | pass | mIoU37_FL36Seg | 0.706 | 0.319 -> 0.081 | 0.58 | miou36_objects=0.698, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s779 | 779 | pass | mIoU37_FL36Seg | 0.699 | 0.339 -> 0.082 | 0.58 | miou36_objects=0.690, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s780 | 780 | pass | mIoU37_FL36Seg | 0.697 | 0.332 -> 0.082 | 0.57 | miou36_objects=0.689, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s781 | 781 | pass | mIoU37_FL36Seg | 0.687 | 0.316 -> 0.083 | 0.57 | miou36_objects=0.679, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s782 | 782 | pass | mIoU37_FL36Seg | 0.708 | 0.325 -> 0.083 | 0.57 | miou36_objects=0.700, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s783 | 783 | pass | mIoU37_FL36Seg | 0.712 | 0.324 -> 0.082 | 0.57 | miou36_objects=0.704, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s784 | 784 | pass | mIoU37_FL36Seg | 0.725 | 0.318 -> 0.082 | 0.57 | miou36_objects=0.718, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s785 | 785 | pass | mIoU37_FL36Seg | 0.698 | 0.327 -> 0.082 | 0.57 | miou36_objects=0.690, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s786 | 786 | pass | mIoU37_FL36Seg | 0.716 | 0.322 -> 0.082 | 0.57 | miou36_objects=0.708, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s787 | 787 | pass | mIoU37_FL36Seg | 0.715 | 0.329 -> 0.082 | 0.57 | miou36_objects=0.708, peak_vram_gb=3.720, params=1159834 |
| seg_fastscnn_s788 | 788 | pass | mIoU37_FL36Seg | 0.698 | 0.331 -> 0.081 | 0.57 | miou36_objects=0.690, peak_vram_gb=3.720, params=1159834 |

S verdict rule: completed; training loss of the last 10 % of the steps <= 0.8 x the first 10 % (1.05 for a fine-tune that starts from a converged model, 0.95-1.0 for adaptation); value >= the job's minimum (stored in `results/<run>/result.json`). `loss.jsonl` holds every step.

## Weights (Release v1.0)

| file | run | SHA-256 |
|---|---|---|
| p2x_shared_model.pth | p2x_shared | `26e4357d7b92933a96db3e04b1dfa7e18e86c2a1c45186b9e9bbe50963594ed9` |

## Reproduce

```bash
git clone https://github.com/Statera-Workshop/OD_Image_1-Stage_CenterNet od_repo && git -C od_repo checkout f323948   # FL36 generator + detector code
export P2_ROOT=$PWD/p2 P2_OD_REPO=$PWD/od_repo   # FL36: generate with od_repo/data_processing_fl36.py into $P2_ROOT/datasets
cd code && python data_prep.py fl36c && python data_prep.py semseg   # derived FL36-C / FL36_SemSeg
python p2_extra.py --method shared --name p2x_shared --epochs 30 --lr 0.0001
```

Environment of the results: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4, torchvision 0.20.1. Detector, data, loss, post-processing and mAP50 come unchanged from Statera-Workshop/OD_Image_1-Stage_CenterNet (commit f323948); `code/` adds only the method and the per-step loss log.

## Limitations

- S level: one seed per row, no hyper-parameter search, short schedules (CenterNet 30 epochs; official 140).
- The data are small and controlled; nothing here is a robot, Jetson or driving-stack result.
- Laptop GPU numbers (time, memory) are for reference only.
