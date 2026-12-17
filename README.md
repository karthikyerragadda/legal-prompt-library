# Legal Prompt Library

![Python](https://img.shields.io/badge/Python-3.10+-8B6F47?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-app-A0826D?logo=streamlit&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-Haiku%204.5-D4A373)
![License](https://img.shields.io/badge/license-MIT-6B5B4B)

A structured library of engineered prompts for analysing legal documents, with a Streamlit app to try each prompt and a built-in evaluation that scores all of them at once.

## Prompts included

| Prompt | What it does |
|---|---|
| **Plain English Summary** | Summarises a legal document in simple language |
| **Key Clause Extractor** | Pulls out deadlines, obligations and penalties |
| **Risk Identifier** | Finds and rates risks in a contract |
| **Party Obligations** | Lists what each party must do |
| **Contract Generator** | Drafts a contract from a plain-language description |

Each prompt is stored as data in `prompts.py` (name, description, system prompt, user template), so adding a new prompt is a single dictionary entry with no other code changes.

## Features

- Run any single prompt against your own legal text
- Evaluate every prompt in one click with keyword-based scoring (`evaluate.py`)
- Inspect each system prompt to see the design decisions behind it

## Quick start

```bash
git clone https://github.com/karthikyerragadda/legal-prompt-library.git
cd legal-prompt-library
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # then add your ANTHROPIC_API_KEY
streamlit run app.py
```

## Limitations

- Keyword scoring measures coverage, not correctness; see [llm-eval-harness](https://github.com/karthikyerragadda/llm-eval-harness) for richer scoring.
- Outputs are a drafting aid, not legal advice.

## License

MIT
