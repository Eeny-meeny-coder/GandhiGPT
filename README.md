# GandhiGPT

A character-level Transformer trained on writings by Mahatma Gandhi. GandhiGPT is an educational experiment in language modeling—not a factual chatbot or a representation of Gandhi’s views.

🌐 **[Try the live demo](https://prashantjangir-git-hub.github.io/GandhiGPT/)** · **[View the repository](https://github.com/prashantjangir-git-hub/GandhiGPT)**

## About the Project

GandhiGPT learns patterns from a text dataset of Gandhi’s writings and generates text one character at a time. The project explores how a small decoder-only Transformer can learn language patterns from a large text corpus.

Generated text is AI-generated and should not be treated as authentic quotations or statements by Mahatma Gandhi.

## Model Specifications

| Parameter | Value |
|---|---|
| Architecture | Decoder-only Transformer |
| Tokenization | Character-level |
| Vocabulary size | 205 |
| Embedding dimension | 64 |
| Attention heads | 4 |
| Transformer layers | 4 |
| Context length | 32 characters |
| Training iterations | 5,000 |
| Approximate parameters | 228K |
| Framework | PyTorch |

Reported training loss: **1.5976**  
Reported validation loss: **1.5955**

**Pretrained checkpoint:** [`checkpoints/gandhi_gpt_checkpoint.pth`](checkpoints/gandhi_gpt_checkpoint.pth)

## Dataset

The training data is derived from the [Gandhi Dataset](https://github.com/AbelTheGeorge/Gandhi-Dataset) by AbelTheGeorge.

The prepared text contains approximately 79.4 million characters across 90,915 lines. The cleaned dataset is not included in this repository.

Please refer to the original dataset source for its licensing and usage terms.

## Project Structure

```text
GandhiGPT/
├── checkpoints/
│   └── gandhi_gpt_checkpoint.pth
├── data/
├── app.py
├── gandhi_generate.py
├── gandhi_gpt.ipynb
├── index.html
├── script.js
├── style.css
├── requirements.txt
└── README.md
```

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/prashantjangir-git-hub/GandhiGPT.git
cd GandhiGPT
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the application

```bash
python app.py
```

Open the local address shown in your terminal.

## Contributing

Contributions are welcome! You can help improve the project by:

- Reporting bugs or suggesting features through GitHub Issues.
- Improving the interface, accessibility, or user experience.
- Improving model inference, documentation, or code quality.
- Testing the application and submitting focused pull requests.

For larger changes, please open an issue first to discuss the proposed improvement.

## Limitations

- The model is small and experimental; generated text may be repetitive, incoherent, or inaccurate.
- It does not verify facts or understand historical context.
- Generated text is not attributable to Mahatma Gandhi.
- The model and demo are intended for educational and research exploration.

## Acknowledgements

- [AbelTheGeorge/Gandhi-Dataset](https://github.com/AbelTheGeorge/Gandhi-Dataset) for the source dataset.
- The PyTorch team and open-source community for the tools and resources that made this project possible.

## License

The original source code and documentation are licensed under the MIT License. See [`LICENSE`](LICENSE) for details.

The dataset, trained checkpoint, and other third-party materials may be subject to separate terms. Please check their respective licenses before reuse.

---

Made as a learning project exploring language modeling with a small Transformer.
