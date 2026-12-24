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