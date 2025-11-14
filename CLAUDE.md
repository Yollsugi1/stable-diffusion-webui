# CLAUDE.md - Stable Diffusion WebUI Guide for AI Assistants

This document provides comprehensive guidance for AI assistants working with the AUTOMATIC1111 Stable Diffusion WebUI codebase. Last updated: 2025-11-14

## Table of Contents
1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Key Components](#key-components)
4. [Development Workflows](#development-workflows)
5. [Code Conventions](#code-conventions)
6. [Extension Development](#extension-development)
7. [Testing](#testing)
8. [Common Tasks](#common-tasks)
9. [Important Patterns](#important-patterns)
10. [Pitfalls to Avoid](#pitfalls-to-avoid)

---

## Repository Overview

**Project**: AUTOMATIC1111/stable-diffusion-webui
**Description**: Browser-based interface for Stable Diffusion built on Gradio and FastAPI
**License**: AGPL-3.0
**Language**: Python (186 files, ~22,500 lines in modules/)
**Entry Points**: `launch.py` → `webui.py`

### Key Features
- Text-to-image and image-to-image generation
- Extensive model support (SD 1.x, 2.x, SDXL, with refiner support)
- Plugin/extension system with 10+ built-in extensions
- REST API alongside web UI
- Advanced features: LoRA, textual inversion, hypernetworks, face restoration, upscaling
- Training capabilities for embeddings and hypernetworks

---

## Codebase Structure

### Top-Level Directory Layout

```
/
├── launch.py                   # Primary entry point
├── webui.py                    # Application launcher (UI + API)
├── webui.sh / webui.bat       # Platform-specific launch scripts
├── modules/                    # Core application logic (100+ files)
│   ├── api/                   # FastAPI REST API
│   ├── textual_inversion/     # Textual inversion training
│   ├── hypernetworks/         # Hypernetwork training
│   ├── processing.py          # Core image generation (68KB)
│   ├── ui.py                  # Main UI creation (75KB)
│   ├── shared.py              # Global state and configuration
│   ├── scripts.py             # Script system base class
│   └── sd_*.py                # Stable Diffusion components
├── scripts/                    # User-facing processing scripts
│   ├── xyz_grid.py
│   ├── prompt_matrix.py
│   └── ...
├── extensions/                 # User-installed extensions (empty by default)
├── extensions-builtin/         # Built-in extensions (10 extensions)
│   ├── Lora/
│   ├── LDSR/
│   ├── canvas-zoom-and-pan/
│   └── ...
├── configs/                    # YAML model configurations
├── models/                     # Model storage (7 subdirectories)
│   ├── Stable-diffusion/
│   ├── VAE/
│   ├── Lora/
│   └── ...
├── test/                       # Pytest test suite
├── html/                       # HTML templates
├── javascript/                 # Client-side JavaScript
├── localizations/              # Translation files
└── embeddings/                 # Textual inversion embeddings
```

### Critical Modules Directory (`/modules`)

**Core Files (Always Review First):**
- `shared.py` - Global state, configuration, singleton instances
- `processing.py` - Image generation pipeline (`StableDiffusionProcessing` class)
- `ui.py` - Gradio UI construction
- `scripts.py` - Script/extension base class and loading system
- `cmd_args.py` - Command-line argument definitions (120+ args)

**Model Management:**
- `sd_models.py` - Model loading, switching, caching
- `sd_models_config.py` - Model configuration management
- `sd_vae.py` - VAE handling
- `modelloader.py` - Generic model loading utilities

**Image Generation:**
- `txt2img.py` - Text-to-image interface
- `img2img.py` - Image-to-image interface
- `sd_samplers*.py` - Sampler implementations (7 files)
- `prompt_parser.py` - Prompt parsing and attention weights

**UI Components:**
- `ui_*.py` - 16 UI subsystem files
- `ui_extensions.py` - Extension management UI
- `ui_settings.py` - Settings interface
- `ui_extra_networks.py` - LoRA/embedding picker

**Extension System:**
- `extensions.py` - Extension discovery and management
- `script_callbacks.py` - Hook/callback system for extensions
- `script_loading.py` - Script loading utilities

**Utilities:**
- `images.py` - Image processing utilities
- `devices.py` - CUDA/device management
- `errors.py` - Centralized error handling
- `paths.py` - Path management
- `sysinfo.py` - System information gathering

---

## Key Components

### 1. Application Lifecycle

```
User runs webui.sh/bat
  ↓
launch.py
  ↓
launch_utils.prepare_environment()  # Install dependencies
  ↓
launch_utils.start()
  ↓
webui.py
  ↓
initialize.imports()  # Import all modules
  ↓
initialize.initialize()  # Set up models, extensions
  ↓
webui() or api_only()
  ↓
ui.create_ui()  # Create Gradio interface
  ↓
FastAPI server starts
```

### 2. Image Generation Pipeline

```
User Input (Prompt, Settings)
  ↓
StableDiffusionProcessing object created
  ↓
Scripts modify via before_process(), process()
  ↓
Prompt → PromptParser → CLIP Encoding
  ↓
Extra Networks applied (LoRA, embeddings)
  ↓
Sampler generates latent image
  ↓
VAE decodes latent → pixel image
  ↓
Post-processing (face restoration, upscaling)
  ↓
Image saved with metadata (PNG chunks/EXIF)
  ↓
Results displayed in Gradio gallery
```

### 3. Configuration System

**Runtime-Generated Configs:**
- `config.json` - User settings from Settings tab (flag: `--ui-settings-file`)
- `ui-config.json` - UI component states (flag: `--ui-config-file`)
- `styles.csv` - Saved prompt styles (flag: `--styles-file`)

**Static Configs:**
- `configs/*.yaml` - Model architecture definitions
- `pyproject.toml` - Ruff linter config, pytest settings
- `requirements*.txt` - Dependency management

**Access Configuration:**
```python
from modules import shared

# Access user settings
shared.opts.some_setting

# Access command-line args
shared.cmd_opts.some_arg

# Access global state
shared.sd_model  # Currently loaded model
shared.state     # Processing state
```

### 4. Extension System

**Extension Structure:**
```
extensions/my-extension/
├── preload.py              # (Optional) Called before arg parsing
├── install.py              # (Optional) Installation requirements
├── scripts/
│   └── my_script.py       # Inherits from scripts.Script
├── javascript/
│   └── my_script.js       # (Optional) Client-side code
└── style.css              # (Optional) Custom styles
```

**Script Base Class (`modules/scripts.py`):**
```python
class Script:
    def title(self):
        """Return script name for dropdown"""
        return "My Script"

    def show(self, is_img2img):
        """Return True/False/AlwaysVisible"""
        return True

    def ui(self, is_img2img):
        """Create Gradio UI elements, return list of components"""
        return [some_slider, some_checkbox]

    def run(self, p, *args):
        """Process image (for dropdown scripts)"""
        return processing.process_images(p)

    # For AlwaysVisible scripts:
    def setup(self, p, *args):
        """Called when processing object is set up"""
        pass

    def before_process(self, p, *args):
        """Called very early, modify p, inject hooks"""
        pass

    def process(self, p, *args):
        """Called before processing begins"""
        pass
```

**Available Callbacks (`modules/script_callbacks.py`):**
```python
from modules import script_callbacks

# UI callbacks
script_callbacks.on_before_ui(callback_fn)
script_callbacks.on_ui_tabs(callback_fn)
script_callbacks.on_ui_settings(callback_fn)

# Image processing callbacks
script_callbacks.on_before_image_saved(callback_fn)
script_callbacks.on_image_saved(callback_fn)

# CFG denoiser callbacks
script_callbacks.on_cfg_denoiser(callback_fn)
script_callbacks.on_cfg_denoised(callback_fn)

# App lifecycle
script_callbacks.app_started_callback(callback_fn)
```

---

## Development Workflows

### Setting Up Development Environment

1. **Clone repository**
   ```bash
   git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
   cd stable-diffusion-webui
   ```

2. **Run setup** (installs dependencies automatically)
   ```bash
   ./webui.sh  # Linux/Mac
   # or
   webui.bat   # Windows
   ```

3. **Custom launch options** (edit `webui-user.sh` or `webui-user.bat`)
   ```bash
   export COMMANDLINE_ARGS="--medvram --xformers --api"
   ```

### Running the Application

**Full UI + API:**
```bash
python launch.py
# or
./webui.sh
```

**API only (no web UI):**
```bash
python launch.py --nowebui
```

**Test server:**
```bash
python launch.py --test-server
```

### Running Tests

```bash
# Start test server in one terminal
python launch.py --test-server

# Run tests in another terminal
pytest test/

# Run specific test file
pytest test/test_txt2img.py

# Run with verbose output
pytest test/ -v
```

### Linting and Code Quality

**Ruff (configured in `pyproject.toml`):**
```bash
# Install ruff
pip install ruff

# Run linter
ruff check .

# Auto-fix issues
ruff check --fix .
```

**ESLint (for JavaScript):**
```bash
npm install
npm run lint
```

### Git Workflow

**Important**: Extensions directory is gitignored. Built-in extensions are in `extensions-builtin/`.

**Typical workflow:**
1. Create feature branch
2. Make changes
3. Test thoroughly
4. Commit with descriptive messages
5. Push and create PR

**Commit message style** (review `git log` for examples):
- Concise, descriptive
- Focus on "what" and "why"
- Reference issues when relevant

---

## Code Conventions

### Python Style

**Naming Conventions:**
- **Files**: `lowercase_with_underscores.py`
- **Classes**: `PascalCase`
- **Functions/Variables**: `snake_case`
- **Constants**: `UPPER_CASE`
- **UI-related files**: `ui_*.py` prefix
- **SD-specific files**: `sd_*.py` prefix

**Type Hints:**
- Use type hints for function parameters and return types
- Example from `sd_models.py`:
  ```python
  def load_model(checkpoint_info: CheckpointInfo) -> None:
      pass
  ```

**Docstrings:**
- Use for public functions and classes
- Explain parameters, return values, and behavior
- Example:
  ```python
  def process_images(p: StableDiffusionProcessing) -> Processed:
      """
      Main image processing function.

      Args:
          p: Processing object with all generation parameters

      Returns:
          Processed object containing generated images and info
      """
  ```

**Imports:**
- Standard library imports first
- Third-party imports second
- Local imports last
- Relative imports preferred for modules/ directory
  ```python
  import sys
  import os

  import gradio as gr
  import torch

  from modules import shared, devices, processing
  ```

### Ruff Configuration (`pyproject.toml`)

**Enabled rules:**
- B: flake8-bugbear
- C: mccabe complexity
- I: isort (import sorting)
- W: pycodestyle warnings

**Ignored rules:**
- E501: Line too long
- E731: Lambda assignment
- I001: Import sorting (handled differently)
- C901: Function complexity
- W605: Invalid escape sequences in docstrings

**Per-file ignores:**
- `webui.py`: E402 (Module level import not at top)

### Code Organization Patterns

**1. Singleton Pattern (Global State):**
```python
# In modules/shared.py
sd_model = None  # Single model instance
opts = None      # Single options instance
state = None     # Single state tracker

# Usage in other modules:
from modules import shared
model = shared.sd_model
```

**2. Factory Pattern (Script/Model Loading):**
```python
# scripts.py discovers and instantiates Script subclasses
# sd_models.py creates appropriate model based on config
```

**3. Observer Pattern (Callbacks):**
```python
# Extensions register callbacks for various events
# Events fired at appropriate times during processing
```

### File Location Guidelines

**When to modify:**
- `/modules/` - Core functionality changes
- `/scripts/` - New user-facing scripts
- `/extensions-builtin/` - Built-in extension improvements

**When to create extensions:**
- New features that don't modify core
- Experimental features
- User-specific customizations
- Third-party integrations

**Never modify directly:**
- Generated files: `config.json`, `ui-config.json`
- Downloaded models in `/models/`
- User data in `/embeddings/`, `/outputs/`

---

## Extension Development

### Creating an Extension

**1. Basic Structure:**
```bash
mkdir extensions/my-extension
cd extensions/my-extension
```

**2. Create Script:**
```python
# scripts/my_script.py
import modules.scripts as scripts
import gradio as gr

class MyScript(scripts.Script):
    def title(self):
        return "My Extension"

    def ui(self, is_img2img):
        with gr.Row():
            param1 = gr.Slider(minimum=0, maximum=100, value=50, label="Parameter 1")
        return [param1]

    def run(self, p, param1):
        # Modify p or process as needed
        p.extra_generation_params["My Parameter"] = param1

        # Process images
        from modules import processing
        return processing.process_images(p)
```

**3. AlwaysVisible Script:**
```python
class MyAlwaysOnScript(scripts.Script):
    def title(self):
        return "My Always-On Extension"

    def show(self, is_img2img):
        return scripts.AlwaysVisible

    def ui(self, is_img2img):
        # Return UI components
        return []

    def process(self, p, *args):
        # Modify p before processing
        # This runs for every generation
        pass
```

### Using Callbacks

**Example - Add Custom Tab:**
```python
# In any extension .py file
from modules import script_callbacks
import gradio as gr

def on_ui_tabs():
    with gr.Blocks() as my_tab:
        gr.Textbox(label="My Custom Tab")
    return [(my_tab, "My Tab", "my_tab")]

script_callbacks.on_ui_tabs(on_ui_tabs)
```

**Example - Modify Images Before Save:**
```python
from modules import script_callbacks
from modules.script_callbacks import ImageSaveParams

def on_before_image_saved(params: ImageSaveParams):
    # params.image - PIL Image
    # params.filename - save path
    # params.pnginfo - metadata dict
    params.pnginfo["my_custom_field"] = "value"

script_callbacks.on_before_image_saved(on_before_image_saved)
```

### Adding Command-Line Arguments

**Create `preload.py`:**
```python
# preload.py in extension root
def preload(parser):
    parser.add_argument(
        "--my-extension-option",
        type=str,
        default="default_value",
        help="Description of option"
    )
```

**Access in scripts:**
```python
from modules import shared
value = shared.cmd_opts.my_extension_option
```

### Extension Best Practices

1. **Use callbacks over direct modifications**
2. **Namespace your settings** (prefix with extension name)
3. **Handle errors gracefully** - use `modules.errors.report()`
4. **Add UI settings** via `script_callbacks.on_ui_settings()`
5. **Document your extension** - README.md in extension directory
6. **Test both txt2img and img2img** if applicable
7. **Clean up resources** - remove hooks when disabled

---

## Testing

### Test Structure

**Location**: `/test/`

**Key Files:**
- `conftest.py` - Pytest fixtures
- `test_txt2img.py` - Text-to-image tests
- `test_img2img.py` - Image-to-image tests
- `test_extras.py` - Post-processing tests
- `test_utils.py` - Utility function tests

### Writing Tests

**Example test:**
```python
# test_txt2img.py
import pytest

def test_txt2img_simple(api_client):
    """Test basic txt2img generation"""
    response = api_client.post("/sdapi/v1/txt2img", json={
        "prompt": "a cat",
        "steps": 1,
        "width": 64,
        "height": 64,
    })
    assert response.status_code == 200
    result = response.json()
    assert "images" in result
```

### Test Fixtures (`conftest.py`)

Common fixtures available:
- `img2img_basic_image_base64()` - Base64 test image
- `mask_basic_image_base64()` - Base64 mask image

### Running Specific Tests

```bash
# Single test file
pytest test/test_txt2img.py

# Single test function
pytest test/test_txt2img.py::test_txt2img_simple

# Tests matching pattern
pytest test/ -k "txt2img"

# With output
pytest test/ -v -s
```

---

## Common Tasks

### Task 1: Adding a New Sampler

**Files to modify:**
- `modules/sd_samplers_kdiffusion.py` or `modules/sd_samplers_common.py`

**Steps:**
1. Add sampler configuration to appropriate sampler list
2. Implement sampler function if custom logic needed
3. Add to `list_samplers()` return value
4. Test with txt2img and img2img

### Task 2: Adding a UI Setting

**File**: `modules/shared_items.py` or create in your module

```python
from modules import shared

# In module initialization
shared.options_templates.update({
    "my_setting_name": shared.OptionInfo(
        default_value,
        "Setting description shown in UI",
        section=('section_name', "Section Display Name")
    ),
})
```

### Task 3: Modifying Image Generation Process

**Approaches:**
1. **Via Extension Script** (preferred for non-core features)
2. **Via Callback** (for hooks at specific points)
3. **Direct Modification** (for core behavior changes)

**Example - Inject custom processing:**
```python
# In extension
class CustomProcessing(scripts.Script):
    def title(self):
        return "Custom Processing"

    def show(self, is_img2img):
        return scripts.AlwaysVisible

    def process_batch(self, p, *args, **kwargs):
        # Runs for each batch
        # Modify kwargs['prompts'], kwargs['seeds'], etc.
        pass
```

### Task 4: Adding Model Support

**Files to modify:**
- `modules/sd_models.py` - Model loading logic
- `modules/sd_models_config.py` - Config detection
- `configs/` - Add new model YAML config

**Steps:**
1. Add config file if new architecture
2. Add detection logic to identify model type
3. Add any model-specific handling
4. Test loading and inference

### Task 5: Creating Custom UI Tab

```python
from modules import script_callbacks
import gradio as gr

def create_my_tab():
    with gr.Blocks(analytics_enabled=False) as ui:
        with gr.Row():
            gr.Textbox(label="Input")
            result = gr.Textbox(label="Output")

        # Add more UI elements

    return [(ui, "My Tab", "my_tab_name")]

script_callbacks.on_ui_tabs(create_my_tab)
```

---

## Important Patterns

### 1. Processing Object Pattern

The `StableDiffusionProcessing` object (in `modules/processing.py`) contains all generation parameters:

```python
class StableDiffusionProcessing:
    prompt: str
    negative_prompt: str
    steps: int
    width: int
    height: int
    seed: int
    # ... many more parameters

    extra_generation_params: dict  # For extensions to add metadata
```

**Usage:**
```python
from modules import processing

p = processing.StableDiffusionProcessingTxt2Img(
    prompt="a cat",
    steps=20,
    width=512,
    height=512,
)

# Extensions can modify
p.extra_generation_params["my_param"] = "value"

# Process
processed = processing.process_images(p)
```

### 2. Shared State Pattern

Global state in `modules/shared.py`:

```python
from modules import shared

# Current model
shared.sd_model

# User settings
shared.opts.some_setting

# Processing state (for progress tracking)
shared.state.sampling_step
shared.state.job_count

# Command-line args
shared.cmd_opts.medvram
```

### 3. Hook/Hijack Pattern

The codebase uses "hijacking" to inject optimizations without modifying PyTorch models:

**Example**: `modules/sd_hijack.py`
- Patches attention mechanisms
- Injects custom CLIP handling
- Applies optimizations

**When to use:**
- Need to modify model behavior without changing weights
- Implementing performance optimizations
- Adding features at model execution time

### 4. Lazy Loading Pattern

Models and heavy resources are loaded on-demand:

```python
# models/sd_models.py
def load_model(checkpoint_info=None):
    if checkpoint_info is None:
        checkpoint_info = select_checkpoint()

    # Only load if different or not loaded
    if shared.sd_model is None or checkpoint_info != current_checkpoint:
        # Load model
        pass
```

### 5. Error Handling Pattern

Use centralized error reporting:

```python
from modules import errors

try:
    # Some operation
    pass
except Exception as e:
    errors.report(f"Error in my operation: {e}", exc_info=True)
```

---

## Pitfalls to Avoid

### 1. Model Loading Issues

**Pitfall**: Loading models without checking VRAM
**Solution**: Respect `--medvram`, `--lowvram` flags

```python
from modules import devices, lowvram

if shared.cmd_opts.medvram:
    lowvram.setup_for_low_vram(model, use_medvram=True)
```

### 2. Global State Corruption

**Pitfall**: Modifying shared state without restoration
**Solution**: Save and restore state

```python
from modules import shared

old_value = shared.opts.some_setting
try:
    shared.opts.some_setting = new_value
    # Do work
finally:
    shared.opts.some_setting = old_value
```

### 3. Extension Conflicts

**Pitfall**: Extensions modifying same processing parameters
**Solution**: Use unique keys in `extra_generation_params`

```python
# Bad
p.extra_generation_params["scale"] = 7.5

# Good
p.extra_generation_params["my_extension_scale"] = 7.5
```

### 4. Memory Leaks

**Pitfall**: Not clearing CUDA cache after operations
**Solution**: Use device utilities

```python
from modules import devices

# After heavy operation
devices.torch_gc()  # Garbage collect and clear CUDA cache
```

### 5. UI Component Mismanagement

**Pitfall**: Creating UI components outside Gradio blocks context
**Solution**: Always create within proper context

```python
# Bad
slider = gr.Slider()

# Good
def create_ui():
    with gr.Blocks():
        slider = gr.Slider()
```

### 6. Ignoring AlwaysOn vs Regular Scripts

**Pitfall**: Using `run()` for AlwaysVisible scripts
**Solution**: Use appropriate methods

```python
# For regular scripts: implement run()
# For AlwaysVisible: implement process(), before_process(), etc.
```

### 7. Hardcoded Paths

**Pitfall**: Using absolute paths
**Solution**: Use path utilities

```python
from modules.paths import models_path, data_path
import os

# Bad
path = "/stable-diffusion-webui/models/Lora"

# Good
path = os.path.join(models_path, "Lora")
```

### 8. Blocking UI Operations

**Pitfall**: Long operations in UI thread
**Solution**: Use proper async patterns or background processing

```python
# Gradio handles this automatically for most operations
# For custom operations, ensure they don't block UI
```

### 9. Missing Error Handling

**Pitfall**: Not handling exceptions in extensions
**Solution**: Wrap in try-except with error reporting

```python
from modules import errors

def my_extension_function():
    try:
        # Operation
        pass
    except Exception as e:
        errors.report("My Extension Error", exc_info=True)
        return None  # Graceful degradation
```

### 10. Ignoring Dependencies

**Pitfall**: Adding dependencies without updating requirements
**Solution**: Update appropriate requirements file

```python
# Add to requirements.txt (unpinned)
# or requirements_versions.txt (pinned)
```

---

## Additional Resources

### Documentation
- **Main README**: `/README.md` - Installation and features
- **Wiki**: https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki
- **API Docs**: Available in wiki, auto-generated from UI
- **Changelog**: `/CHANGELOG.md` - Version history

### Code References

**Most Important Files to Understand:**
1. `modules/shared.py` - Global state (88 lines, highly imported)
2. `modules/processing.py` - Generation pipeline (1500+ lines)
3. `modules/ui.py` - UI construction (2000+ lines)
4. `modules/scripts.py` - Extension base class (500+ lines)
5. `modules/sd_models.py` - Model management (800+ lines)

**Common Import Patterns:**
```python
from modules import shared, devices, processing, scripts
from modules.script_callbacks import ImageSaveParams, CFGDenoiserParams
import modules.scripts as scripts
```

### Development Tips

1. **Start with examples**: Review built-in extensions in `/extensions-builtin/`
2. **Use existing patterns**: Don't reinvent - follow established code patterns
3. **Test incrementally**: Test changes immediately, don't accumulate untested code
4. **Check git history**: Use `git log` and `git blame` to understand why code exists
5. **Monitor issues**: GitHub issues often contain solutions to common problems
6. **Read docstrings**: Many functions have detailed usage documentation
7. **Use the API**: Test via `/docs` endpoint when server is running
8. **Profile performance**: Use `modules/timer.py` utilities for timing operations

### Quick Reference: File Locations

| Task | File Location |
|------|---------------|
| Add UI setting | `modules/shared_items.py` |
| Add command-line arg | `modules/cmd_args.py` |
| Modify sampling | `modules/sd_samplers*.py` |
| Add upscaler | `modules/upscaler.py` + new implementation |
| Modify prompt parsing | `modules/prompt_parser.py` |
| Add callback hook | `modules/script_callbacks.py` |
| Create extension | `extensions/your-extension/` |
| Add built-in script | `scripts/your_script.py` |
| Model config | `configs/your-model.yaml` |

### Quick Reference: Common Imports

```python
# Core imports
from modules import shared, devices, processing, scripts, images
from modules import sd_models, sd_samplers, prompt_parser

# UI imports
import gradio as gr
from modules import ui, ui_common, ui_components

# Extension development
from modules import script_callbacks, extensions, script_loading
import modules.scripts as scripts

# Utilities
from modules import errors, paths, timer, sysinfo
from modules.paths import models_path, data_path, script_path

# External
import torch
import numpy as np
from PIL import Image
```

---

## Version Information

- **Document Version**: 1.0
- **Last Updated**: 2025-11-14
- **Codebase Version**: Based on commit 5ef669d (release_candidate merge)
- **Major Features**: SD 1.x, 2.x, SDXL, refiner support, extensive sampler collection

---

## Maintenance Notes for AI Assistants

When working with this codebase:

1. **Always check `shared.py` first** to understand global state
2. **Review recent commits** with `git log` before making changes
3. **Test with minimal parameters** first (low steps, small resolution)
4. **Use the test server** (`--test-server` flag) when running tests
5. **Check extension compatibility** - extensions may conflict
6. **Respect memory constraints** - consider `--medvram` users
7. **Follow existing patterns** - consistency is important
8. **Document your changes** - add docstrings and comments
9. **Use type hints** - helps with IDE support and clarity
10. **Test both txt2img and img2img** - many features affect both

---

**This document should be updated whenever:**
- Major architectural changes occur
- New extension patterns emerge
- Common pitfalls are discovered
- Development workflows change
- New AI assistants join the project

**Maintainer**: This file is maintained for AI assistant guidance. Human developers should refer to the wiki and README.md for primary documentation.
