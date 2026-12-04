# Setting the Virtual Environment

uv init turns the folder into a project and writes pyproject.toml, a .python-version file and a starter main.py. uv venv creates the environment in a .venv folder. So it activates the environment with .venv\Scripts\activate; on macOS and Linux the command is source .venv/bin/activate.

## For Pip

```python
python -m venv .venv
source .venv/bin/activate
# Windows: .venv\Scripts\activate

```

### For uv

```python
pip install uv                   # once; docs.astral.sh/uv also has a one-line installer
uv init                          # writes pyproject.toml, .python-version and main.py
uv venv                          # creates the .venv folder
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```

### PowereShell Setup

Use irm to download the script and execute it with iex:

```powershall
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Inititializing the uv

```bash
uv init
```

### Installing Libraries

In requirement.txt:

```python
langchain
langchain-community
langchain-google-genai
langchain-groq
python-dotenv
```

In terminal :

```bash
uv add -r requirements.txt
```

![alt text](image.png)