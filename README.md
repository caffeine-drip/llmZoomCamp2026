pip install uv

mkdir llm-zoomcamp-2026-code
cd llm-zoomcamp-2026-code
uv init

uv add requests minsearch openai jupyter python-dotenv

start the env:

.\.venv\Scripts\Activate.ps1


uv run python -m ipykernel install --user --name llm-zoomcamp-2026-code --display-name "llm-zoomcamp-2026-code"