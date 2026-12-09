# sign-to-subtitle

Official PyTorch implementation for the following paper:
> **Deep Understanding of Sign Language for Sign to Subtitle Alignment**<br>
> [Youngjoon Jang](https://art-jang.github.io)\*, [Jeongsoo Choi](https://choijeongsoo.github.io)\*, [Junseok Ahn](https://junseok520.github.io), [Joon Son Chung](https://mm.kaist.ac.kr/joon)<br>
> IEEE Transactions on Multimedia<br>
> \[[Paper](https://arxiv.org/abs/2503.03287)\]

## Model Checkpoints
Download and place this checkpoint as `inference_output/finetune_self_training/checkpoints/model_best.pt`

  Dataset | frame-acc (%) ↑ | F1@.10 ↑ | F1@.25 ↑ | F1@.50 ↑ | Model
  :---:|:---:|:---:|:---:|:---:|:---:
  [BOBSL](https://www.robots.ox.ac.uk/~vgg/data/bobsl) | 77.22 | 81.39 | 75.03 | 63.81 | [download](https://drive.google.com/file/d/1TcloBzQt2TQkJ9zNxHE7js0G_Qpq6HXh/view)

## SAT+ subtitles (BOBSL)
Signing-aligned BOBSL subtitles produced by our model (SAT+, 1.37M subtitles in 2,236 episodes) are provided as timings only in
[`data/bobsl_sat_plus_timings.json.gz`](data/bobsl_sat_plus_timings.json.gz)
(`{episode: [[start, end], ...]}`, `HH:MM:SS.mmm`). The subtitle text is not redistributed: subtitle `i` of an episode
corresponds to subtitle `i` of the official BOBSL v1.4 `audio_aligned_heuristic_correction` file, or of `auto_sat_aligned`
for episodes without one ([BOBSL download page](https://www.robots.ox.ac.uk/~vgg/data/bobsl/)).
[LiTFiE](https://github.com/art-jang/LiTFiE) provides `scripts/prepare_bobsl.py`, which rebuilds the full SAT+ subtitles from these files.

## Train
```bash
# pretrain with word data
commands/word_pretrain.sh
# train with audio-aligned subtitles
commands/train.sh
# finetune with munally aligned subtitles
commands/finetune.sh
# generate pseudo labels for self-training
commands/test_for_self_training.sh
# further train with pseudo labelled subtitles
commands/train_self_training.sh
# final finetune with munally aligned subtitles
commands/finetune_self_training.sh
```

## Test
```bash
commands/test_self_training.sh
```

## Acknowledgement
This repository is built using [subtitle_align](https://github.com/hannahbull/subtitle_align). We appreciate the open source of the project.

## Citation
If our work is useful for you, please cite the following paper:
```bibtex
@article{jang2026deep,
  title={Deep Understanding of Sign Language for Sign to Subtitle Alignment},
  author={Jang, Youngjoon and Choi, Jeongsoo and Ahn, Junseok and Chung, Joon Son},
  journal={IEEE Transactions on Multimedia},
  volume={28},
  pages={7647--7659},
  year={2026}
}
```

