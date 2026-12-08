# OVOD Chapter 4: On-Demand Open-Vocabulary Detection with Frozen Qwen3-VL

Implementation of Chapter 4 engineering specification (`S` / `F` / `A` / `K` strategies) using frozen `Qwen/Qwen3-VL-4B-Instruct` (`revision: ebb281ec70b05090aa6165b016eac8ec08e71b17`).

## Quick Start (Local E0 Tests)

```bash
pip install -r requirements.txt
pytest -v
```

## CLI Contract

```bash
python -m ch4 doctor --config configs/base.json
python -m ch4 prepare --dataset coco --images /path/to/coco --annotations /path/to/instances_val2017.json --seed 20261208 --split val --n 500 --out manifests
python -m ch4 smoke --manifest manifests/coco-smoke.json
python -m ch4 pilot --config configs/base.json --manifest manifests/coco-dev.json --out runs/pilot
python -m ch4 tune --dataset coco --manifest manifests/coco-dev.json --out frozen/coco
python -m ch4 infer --frozen frozen/coco --manifest manifests/coco-val.json --condition A --out runs/coco-A --resume
python -m ch4 evaluate --run runs/coco-A --annotations /path/to/instances_val2017.json --manifest manifests/coco-val.json --out metrics/coco-A
python -m ch4 benchmark --frozen frozen/coco --manifest manifests/coco-val.json --conditions S,F,A,K --out timing/coco
python -m ch4 report --runs runs --metrics metrics --timing timing --out report
```

## Google Colab Pro Workflow

Open `colab/ovod_ch4_colab.ipynb` in Google Colab Pro, mount Google Drive (`/content/drive/MyDrive/ovod_ch4`), and run the cells sequentially for E0 -> E1 -> E2 -> E3/E4 -> E5.
