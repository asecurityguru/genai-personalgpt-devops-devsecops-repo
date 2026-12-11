### Project Modified by ASG and Raghu The Security Expert

This project is inspired by [privateGPT](https://github.com/imartinez/privateGPT) and [ollama](https://github.com/jmorganca/ollama).

> **Update (December 2026):** the dependencies were refreshed so the project installs on a current Windows, macOS or Linux machine **without Microsoft C++ Build Tools**. If you followed an older version of the video, see [What changed](#what-changed-december-2026) and [Troubleshooting](#troubleshooting) at the bottom of this page. The commands in Steps 1-6 are unchanged.

### Prerequisites

**Microsoft C++ Build Tools are no longer required.** The video lectures show installing them; you can skip that step now. Every package in `requirements.txt` installs from a prebuilt wheel on Windows with Python 3.11.

> Use **Python 3.11** exactly, as shown in Step 1. Some prebuilt Windows packages used here are only published up to Python 3.11; on Python 3.12/3.13 pip falls back to compiling from source and asks for C++ Build Tools again.

Download Miniconda from Github [here](https://github.com/asecurityguru/miniconda-for-genai-devops-devsecops-case-study)

Download Miniconda [here](https://docs.anaconda.com/miniconda/miniconda-install/)

Download Ollama [here](https://ollama.com/download)


### Step 1: Set Up a Virtual Environment
Create a virtual environment named `personalGPT` using conda. This will help isolate the project dependencies and keep your main Python environment clean.
```sh
conda create -n personalGPT python=3.11
conda activate personalGPT
```

### Step 2: Install the Required Packages
Install all the necessary packages specified in the requirements.txt file. This ensures that your project has all the dependencies it needs to run properly.

```
pip install -r requirements.txt
```

### Step 3:  Pull the Models
If you do not already have models loaded in Ollama, pull the required models. Make sure Ollama is running on your system, which can be downloaded from Ollama.
#### Make sure to have Ollama running on your system from https://ollama.ai
```
ollama pull mistral
```

### Step 4: Prepare Your Input Documents
Create a directory named input_documents and place all your files in this folder. This is where your documents will be stored and processed.


### Step 5: Ingest the files 
Run the ingestion script to process the files you have placed in the input_documents directory. Use python3 if you are on macOS.

```
python ingest.py
```


### Step 6: Run the Application
Execute the main script to start the application. Use python3 if you are on macOS. This will allow you to interact with your documents.
```
python myPersonalGPT.py
```

#### Now, you can enter queries and interact with your documents. For example:
```
Enter a query: Find the error or 500 log entry in the file along with the api details. Provide details about the error and the steps that can help fix this error
```

### Trying a Different Model
To experiment with a different model, pull the desired model and run the application with the new model specified.
```
ollama pull llama2:13b
MODEL=llama2:13b python myPersonalGPT.py
```

### Adding more files
To add more files, simply place them in the input_documents directory. The supported file extensions include:

Put any and all your files into the `input_documents` directory

The supported extensions are:

- `.csv`: CSV,
- `.docx`: Word Document,
- `.doc`: Word Document,
- `.enex`: EverNote,
- `.eml`: Email,
- `.epub`: EPub,
- `.html`: HTML File,
- `.md`: Markdown,
- `.msg`: Outlook Message,
- `.odt`: Open Document Text,
- `.pdf`: Portable Document Format (PDF),
- `.pptx` : PowerPoint Document,
- `.ppt` : PowerPoint Document,
- `.txt`: Text file (UTF-8),

---

### What changed (December 2026)

These are small fixes. The code walkthrough in the videos still matches, and the commands are identical.

| File | Change | Why |
|---|---|---|
| `requirements.txt` | Removed `llama-cpp-python` and `gpt4all` | Never used by the code (the LLM runs in Ollama). `llama-cpp-python` had to be compiled with C++ and CMake on Windows. |
| `requirements.txt` | `chromadb` 0.4.7 → 0.4.15 | 0.4.7 needs `chroma-hnswlib` 0.7.2, which has no Windows wheel and must be compiled. 0.4.15 uses a prebuilt one and has the same API. |
| `requirements.txt` | Added `posthog<6` and `numpy<2` | posthog 6 breaks chromadb 0.4.x telemetry (`capture() takes 1 positional argument but 3 were given`). NumPy 2 is not supported by chromadb 0.4.x. |
| `constants.py` | Added `is_persistent=True` | Required by chromadb 0.4.x for the database to be saved to the `db` folder when these settings are used. |
| `ingest.py`, `myPersonalGPT.py` | Pass `client_settings=CHROMA_SETTINGS` | The "telemetry off" setting in `constants.py` was defined but never applied. |
| `ingest.py` | `does_vectorstore_exist()` also detects `chroma.sqlite3` | Running `python ingest.py` twice no longer stores every chunk twice. Duplicates were crowding the error out of the search results. |
| `db/` folder | Removed from the repository (now in `.gitignore`) | It contained leftover data from an unrelated document that was mixed into answers. `ingest.py` creates it on first run. |

### Troubleshooting

**`pip install -r requirements.txt` asks for Microsoft Visual C++ 14.0 / Build Tools, or fails building `chroma-hnswlib`**
You are on an older copy of `requirements.txt` or a Python version other than 3.11. Pull the latest repository, then recreate the environment:
```
conda deactivate
conda remove -n personalGPT --all
conda create -n personalGPT python=3.11
conda activate personalGPT
pip install -r requirements.txt
```

**`Failed to send telemetry event ...: capture() takes 1 positional argument but 3 were given`**
Harmless, but fixed by `posthog<6` in the updated requirements. On an existing environment: `pip install "posthog<6"`.

**The answer mentions successful (200/201) requests instead of the 500 error**
1. Delete the `db` folder and run `python ingest.py` once to remove duplicate chunks from earlier runs.
2. Name what you are looking for in the query. "Find the error or 500 log entry..." (the example above) retrieves the right chunk more reliably than a generic "find errors".
3. Give the model more context: `TARGET_SOURCE_CHUNKS=8 python myPersonalGPT.py` (Windows PowerShell: `$env:TARGET_SOURCE_CHUNKS=8; python myPersonalGPT.py`).
4. Check the source chunks printed under the answer. If the 500 entry is there, retrieval worked and a larger model (for example `MODEL=llama3.1`) will usually describe it better.

### Open WebUI with a local model (code explanation demo)

Newer Open WebUI releases enable **Native (agentic) function calling** and **Builtin Tools** for every model by default. Small local models such as `llama3.1` (8B) or `codellama` then often reply with tool descriptions (`create_tool`, `create_tasks`, `update_task`, ...) instead of answering. In Native mode an attached file is also not inserted into the prompt automatically. To get the behaviour shown in the video:

1. **Turn off Builtin Tools for the model:** Workspace → Models → edit your model (for example `llama3.1`) → Capabilities → uncheck **Builtin Tools** → Save.
2. **Make sure the file is actually sent to the model.** Use one of these:
   - After attaching the file (for example `WeatherInquiryController.java`), click it and choose **Use Entire Document** (full context). Best for a single source file.
   - Or, in the chat: Chat Controls → Advanced Params → **Function Calling** → **Legacy**. This restores automatic document retrieval.
3. **Give the model enough context:** Chat Controls → Advanced Params → **Context Length (num_ctx)** → `8192`, so the whole file fits.
4. Ask a focused question, for example: *"Explain what WeatherInquiryController.java does, method by method, and list any bugs or security issues."*

Pasting the code directly into the chat message also works once Builtin Tools are off.
