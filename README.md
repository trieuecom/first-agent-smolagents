# First Agent with smolagents

My first AI agent, built for Unit 1 of the [Hugging Face Agents Course](https://huggingface.co/learn/agents-course). It answers questions by writing Python code that calls tools.

## Demo

> "What time is it in Ho Chi Minh City, and what is the weather there?"

The agent calls both tools in a single step, then combines the results.

## Tools

| Tool | What it does |
|---|---|
| `get_weather` | Current temperature and wind speed for a city, from the Open-Meteo API |
| `get_current_time_in_timezone` | Current local time in a timezone |

**Stack:** smolagents `CodeAgent`, Qwen2.5-Coder-32B-Instruct, Gradio

## Run locally
```bash
# macOS or Linux
git clone https://github.com/trieuecom/first-agent-smolagents.git
cd first-agent-smolagents
python -m venv .venv
source .venv/bin/activate  

# Windows: .venv\Scripts\activate
pip install -r requirements.txt gradio==5.23.1
export HF_TOKEN=your_token_here  
# Windows PowerShell: $env:HF_TOKEN="your_token_here"
python app.py
```

## What I fixed along the way

- **Model calls failed:** the provider only accepted plain text messages, so I set `flatten_messages_as_text=True`.
- **The UI hid the real error:** token counts were `None` after a failed call and crashed the UI. I default them to `0`.

## Credits

Based on the course template (https://huggingface.co/spaces/agents-course/First_agent_template). I wrote the weather tool and made the fixes above.
