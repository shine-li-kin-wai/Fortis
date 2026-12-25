# Deployment Notes

## 19 December 2026 – Day 1

* Forked kenobicjj/Fortis
* Switched to Python 3.12 to resolve dependency build issues
* Created virtual environment and installed requirements
* Successfully launched Fortis desktop application
* Model download completed (Qwen3.5 2B)
* Currently running in stub mode due to llama-cpp-python CPU compatibility issue (Windows Error 0xc000001d)
* Basic engagement creation and chat interface tested successfully

Next steps:

* Resolve model loading issue
* Test full document analysis and report generation

## 23 December 2026 – Model Loading Fix and Day 2 Testing

### Model Loading Fix

**Problem**
- Model failed to load with Windows Error 0xc000001d
- Cause: llama-cpp-python binary used AVX2 instructions not supported by the CPU

**Solution**
- Uninstalled existing llama-cpp-python
- Reinstalled with AVX2 disabled:
  CMAKE_ARGS="-DLLAMA_AVX2=off" FORCE_CMAKE=1 pip install llama-cpp-python --no-cache-dir
- Model now loads and generates real responses

**Result**
- Fortis fully functional with real model
- No longer requires stub mode

### Day 2 Testing

**Tests performed**
- Document upload and indexing: Yes (3 files indexed)
- Chat with real model: Yes (detailed security responses with framework mappings)
- Report generation: Failed (error: "Analysis model returned malformed output")

**What worked**
- Real model responses after AVX2 fix
- Document ingestion and indexing
- Engagement creation and management

**What still needs work**
- Report generation produces malformed output error

### Report Generation Issue (24 December 2026)

**Problem**
- Report generation fails with "Analysis model returned malformed output"
- Cause: Qwen3.5 2B frequently returns invalid or incomplete JSON for structured output

**Attempted fixes**
1. Improved `_parse_json_response` to handle markdown fences, trailing commas, and truncated JSON
2. Strengthened the system prompt to require JSON-only output

**Result**
- Still fails consistently with the current model
- Known limitation when using a small local model for structured JSON generation

**Possible future improvements**
- Use a larger model (4B/7B)
- Change report generation to accept plain text instead of requiring JSON
- Further prompt engineering

## 25 December 2026 – Enhancement Plan

### Overview
The following enhancements are planned to improve the usability and robustness of Fortis. Each enhancement will be developed, tested, and committed separately.

### Enhancement 1: Improved Error Handling
**Goal**: Provide clearer error messages when report generation fails.

**Approach**:
- Modify the error response in the report generation flow
- Replace the generic "malformed output" message with a more informative message explaining that the current model has difficulty producing valid JSON

**Expected outcome**:
- Users receive a clearer explanation when report generation fails

### Enhancement 2: Logging for Debugging
**Goal**: Log the raw model output when JSON parsing fails.

**Approach**:
- Add logging in `_parse_json_response` or `_call_json` to record the raw text returned by the model
- Write the raw output to the server log

**Expected outcome**:
- Easier debugging of model output issues in the future

### Enhancement 3: UI Improvements
**Goal**: Improve user feedback during long-running operations.

**Approach**:
- Add a loading indicator or status message when generating a report
- Display "Generating report..." or similar feedback in the UI

**Expected outcome**:
- Better user experience when waiting for report generation

### Enhancement 4: Document List Display
**Goal**: Show the list of uploaded files in the current engagement.

**Approach**:
- Display the filenames of uploaded documents in the UI
- Make it easier for users to see what documents are currently available for analysis

**Expected outcome**:
- Improved visibility of uploaded documents

### Timeline
- 26–27 Dec: Enhancement 1 (Error Handling)
- 28–29 Dec: Enhancement 2 (Logging)
- 30–31 Dec: Enhancement 3 (UI)
- 1–2 Jan: Enhancement 4 (Document List)
- 3–5 Jan: Final evaluation report