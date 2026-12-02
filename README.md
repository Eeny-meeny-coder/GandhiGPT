# GandhiGPT

A small, character-level GPT-style language model trained on writings associated with Mahatma Gandhi.

[🌐 Try the live website](https://prashantjangir-git-hub.github.io/GandhiGPT/) · [💻 View the repository](https://github.com/prashantjangir-git-hub/GandhiGPT)

GandhiGPT is an educational project exploring how a GPT-style language model is built—from preparing a text dataset and training a Transformer to generating text through a web application.

> **Note:** GandhiGPT generates experimental text based on patterns in its training data. It is not a factual chatbot, and its output should not be attributed to Mahatma Gandhi.

## What you can explore

- An interactive text-generation website
- A character-level, decoder-only Transformer implemented in PyTorch
- A Python API that connects the trained model to the website
- The training notebook and text-generation script
- A simple example of deploying an ML model as a web application

## How it works

GandhiGPT learns to predict the next character in a sequence. Given a prompt, it repeatedly predicts and samples the next character to generate a continuation.

```text
Prompt
  ↓
Character encoding
  ↓
Transformer model
  ↓
Next-character prediction
  ↓
Generated text
```

Unlike a conventional chatbot, GandhiGPT does not retrieve facts or answer questions from a knowledge base. It generates text from patterns learned during training.

## Model details

| Specification | Value |
| --- | --- |
| Architecture | Decoder-only Transformer |
| Tokenization | Character-level |
| Vocabulary size | 205 characters |
| Embedding dimension | 64 |
| Attention heads | 4 |
| Transformer layers | 4 |
| Context length | 32 characters |
| Training iterations | 5,000 |
| Parameters | Approximately 228K |
| Framework | PyTorch |

Reported final training loss: `1.5976`  
Reported final validation loss: `1.5955`

These losses measure the model’s character-prediction objective, not factual accuracy or conversational ability.

## Dataset

The model was trained on a cleaned text dataset derived from [AbelTheGeorge/Gandhi-Dataset](https://github.com/AbelTheGeorge/Gandhi-Dataset).

The prepared text contains approximately 79.4 million characters and 90,915 lines. The original dataset is not included in this repository.

See [`data/README.md`](data/README.md) for dataset details and attribution.

## Project structure

```text
GandhiGPT/
├── checkpoints/          # Model checkpoint and notes
├── data/                 # Dataset information
├── app.py                # Flask API
├── gandhi_generate.py    # Text generation script
├── gandhi_gpt.ipynb       # Training notebook
├── index.html            # Website
├── style.css             # Website styles
├── script.js             # Website interactions
├── requirements.txt      # Python dependencies
└── README.md
```

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/prashantjangir-git-hub/GandhiGPT.git
cd GandhiGPT
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Generate text

Make sure the trained checkpoint is available at `checkpoints/gandhi_gpt_checkpoint.pth`, then run:

```bash
python gandhi_generate.py --prompt "Truth" --tokens 300
```

Change the prompt and token count to experiment with different continuations.

### 4. Run the API

```bash
python app.py
```

The frontend is hosted separately. For local testing, configure the API URL in `script.js` to point to your local backend.

### 5. Train the model

Open `gandhi_gpt.ipynb` in Google Colab or Jupyter Notebook. Training from scratch also requires the cleaned dataset file, `gandhi_clean.txt`, in the location expected by the notebook.

## Contributing

Contributions are welcome! You can help improve GandhiGPT through bug fixes, tests, documentation, interface improvements, and thoughtful feature additions.

**To contribute:**

1. Check the existing [issues](https://github.com/prashantjangir-git-hub/GandhiGPT/issues), or open one to discuss a change.
2. Fork the repository and create a branch for your work.
3. Make a focused change and test it.
4. Open a pull request describing what you changed and why.

Please keep pull requests focused and avoid unrelated changes. If you are unsure where to start, open an issue and ask.

## Limitations

GandhiGPT is a small experimental model built for learning and exploration.

- It generates character-level text and may produce repetition, incomplete sentences, or meaningless output.
- It does not perform factual question answering or internet searches.
- Generated text is not verified historical material.
- Output must not be presented as an authentic quotation or statement by Mahatma Gandhi.

The project demonstrates the foundations of GPT-style pretraining; it does not reproduce Gandhi’s actual voice, opinions, or beliefs.

## Acknowledgements

- **Andrej Karpathy** — for the educational GPT implementation tutorial.
- **AbelTheGeorge** — for the original Gandhi dataset repository.
- **Publications Division, Government of India** — for the underlying collected works referenced in the dataset attribution.

Please consult the original dataset repository and source publications for applicable usage and redistribution terms.

## Disclaimer

GandhiGPT is an independent educational project. It is not affiliated with, endorsed by, or officially associated with Mahatma Gandhi, the Government of India, or the Publications Division.

All generated output is experimental machine-generated text and should not be attributed to Mahatma Gandhi.

## Author

**Prashant Jangir**

Built as a learning project to explore Transformer architecture, GPT-style pretraining, dataset preparation, and deploying a language model as a web application.

If you find the project interesting, try the [live website](https://prashantjangir-git-hub.github.io/GandhiGPT/) or contribute through the [GitHub repository](https://github.com/prashantjangir-git-hub/GandhiGPT).
