# PDF to Markdown Converter Skill

Codex skill for converting local PDF papers to Markdown through MinerU.

The skill keeps PDF preprocessing separate from downstream paper analysis. It creates or reuses a Conda environment named `ai4math`, stores MinerU settings in the current working directory's `.env`, and writes grouped conversion outputs.

## Contents

```text
pdf-to-markdown-converter/
├── SKILL.md
├── agents/openai.yaml
├── references/usage.md
└── scripts/
    ├── bootstrap_pdf_to_markdown.py
    ├── pdf_to_markdown.py
    └── requirements.txt
```

## Requirements

- Codex with local skills support
- Conda or Miniconda on `PATH`
- MinerU API token

## Install

Copy this folder into Codex skills:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R pdf-to-markdown-converter "${CODEX_HOME:-$HOME/.codex}/skills/pdf-to-markdown-converter"
```

Restart Codex or reload skills if your client requires it.

## Usage

Run from the directory where you want `.env` and outputs:

```bash
SKILL_DIR="${CODEX_HOME:-$HOME/.codex}/skills/pdf-to-markdown-converter"
python "$SKILL_DIR/scripts/bootstrap_pdf_to_markdown.py" input.pdf
```

Default output:

```text
./<pdf-stem>_converted/
├── paper.md
├── mineru/
└── conversion_report.json
```

Batch conversion:

```bash
SKILL_DIR="${CODEX_HOME:-$HOME/.codex}/skills/pdf-to-markdown-converter"
python "$SKILL_DIR/scripts/bootstrap_pdf_to_markdown.py" papers/ --batch
```

Batch output:

```text
./outputs_markdown/<pdf-stem>/
├── paper.md
├── mineru/
└── conversion_report.json
```

## Configuration

The bootstrap script prompts for `MINERU_API_TOKEN` if it is missing. It appends defaults to `.env` without overwriting existing values.

For automation, create `.env` first:

```bash
cp .env.example .env
```

Then edit `MINERU_API_TOKEN`.

## Notes

- Do not commit `.env`, PDFs, `*_converted/`, or `outputs_markdown/`.
- `conversion_report.json` records output paths, Markdown character count, status, and smoke-check warnings.
- The bundled converter uses MinerU's API and does not include MinerU service credentials.

## License

MIT. See `LICENSE`.
