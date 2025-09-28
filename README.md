# Next-Word Prediction (NLP)

Trains a simple language model to predict the next word from context. Includes preprocessing, tokenization, training, and evaluation in a notebook.

## Quick start
Create a virtual environment and install dependencies:
python -m venv .venv
..venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook

Open the notebook and run cells in order (prep → train → evaluate).

## Project structure (typical)
data/ # raw data (ignored)
notebooks/ # training/eval notebooks (if you use a folder)
models/ # saved weights (optional, ignored)
outputs/ # generated plots/metrics (ignored)