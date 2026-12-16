# Olympians LLM Application

A Python/Jupyter notebook that uses Cohere through LangChain to answer questions about Greek mythology. Answers are generated from the reference data in `gods.json` and the questions in `questions.csv`.

## Features

- Few-shot prompt construction with LangChain
- Persian-language, short answers based on a local mythology dataset
- Batch generation for 89 questions
- Basic checks for empty answers and answers longer than five words
- Optional CSV, JSON, and ZIP output generation

## Technologies

- Python
- Jupyter Notebook
- pandas
- LangChain Core
- LangChain Cohere
- Cohere API

## Project Structure

- `Olympians.ipynb`: main notebook and execution flow
- `gods.json`: mythology reference data
- `questions.csv`: input questions
- `requirements.txt`: Python dependencies
- `.env.example`: environment variable template

Generated files such as `submission.csv`, `examples.csv`, `model_configs.json`, and `result.zip` are created while running the notebook.

## Installation

Python 3.11 or newer is recommended.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --user --name olympians
```

## Environment Variable

Set a Cohere API key before running the notebook:

```bash
export COHERE_API_KEY="YOUR_COHERE_API_KEY"
```

Alternatively, enter the key when prompted by the notebook. Do not commit the key or a real `.env` file.

## Run the Notebook

1. Start Jupyter in the project directory:
   ```bash
   jupyter notebook Olympians.ipynb
   ```
2. Select the project Python environment and run all cells.
3. Keep `gods.json` and `questions.csv` in the same directory as the notebook.

The notebook makes live Cohere API calls for the test and batch-generation cells. API access and usage limits apply.

## Data Requirements

- `gods.json` must contain the mythology reference records.
- `questions.csv` must contain a `question` column.

## Known Limitations

- Answer quality depends on the selected Cohere model and account access.
- Batch generation requires API calls and may take time.
- Basic output checks do not verify the factual correctness of every answer.
