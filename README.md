# Automated AI Presentation Generator

Generate PowerPoint presentations automatically using AI-generated outlines and slide content.

## Features

- AI-crafted presentation outline tailored to your topic.
- Rich slide bullet points and speaker notes.
- PowerPoint export via `python-pptx`.
- Configurable slide count, language, and OpenAI model.

## Prerequisites

- Python 3.10 or later.
- An OpenAI API key with access to the Responses API (`gpt-4.1` or compatible model).

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

Set your API key (either in the shell or a `.env` file located in the project root):

```bash
setx OPENAI_API_KEY "your-api-key"
```

or create a `.env` file:

```
OPENAI_API_KEY=your-api-key
```

## Usage

```bash
python -m src.ai_presentation "The Future of Quantum Computing" --slides 10
```

Arguments:

- `topic` (positional): Main topic of the presentation.
- `--slides`: Number of slides (default `8`).
- `--language`: Output language (default `English`).
- `--model`: OpenAI model (default `gpt-4.1`).
- `--output-dir`: Folder for the generated `.pptx` (default `output/`).

The script writes a PowerPoint file named after your topic inside the `output/` directory.

## Extending

- Adjust prompts via `PresentationConfig.outline_prompt` and `slide_prompt`.
- Replace `OpenAIContentGenerator` with another provider by implementing the same interface.
- Add custom slide layouts in `_add_bullet_slide` or create specialized slide types.

## Troubleshooting

- **Missing API key**: Ensure `OPENAI_API_KEY` is set before running.
- **Model access errors**: Pick a model you have access to (`--model` flag).
- **Rate limits**: The script retries API calls with exponential backoff, but repeated failures may require manual reruns.

## License

MIT License. See `LICENSE` if provided.

"# automated_ppt" 
