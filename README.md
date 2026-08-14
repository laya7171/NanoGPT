# NanoGPT Playground

A small character-level language model project built with PyTorch.

This repository includes:

- `bigram.py`: baseline bigram language model training script.
- `gpt.py`: transformer-based GPT language model training script.
- `model_test.py`: loads a saved model checkpoint (`model.pkl`) and generates text.
- `cuda_test.py`: quick CUDA availability check.
- `main.ipynb`: notebook experiments.
- `input.txt`: training dataset.

## Requirements

- Python 3.10+
- PyTorch
- Jupyter/IPython stack (optional, for notebook usage)

Dependencies are listed in `requirements.txt`.

## Setup

### 1) Create and activate a virtual environment

PowerShell:

```powershell
python -m venv gpt
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\gpt\Scripts\Activate.ps1
```

### 2) Install dependencies

```powershell
pip install -r requirements.txt
```

## Run

Train bigram model:

```powershell
python bigram.py
```

Train GPT model:

```powershell
python gpt.py
```

Test CUDA:

```powershell
python cuda_test.py
```

Load saved model and generate text:

```powershell
python model_test.py
```

## Notes

- Training scripts read data from `input.txt`.
- Generated checkpoints such as `model.pkl` should not be committed.
- Large or private datasets should be excluded from version control.
