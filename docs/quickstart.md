# Quick start

## Install the local checkout

From the PatchLoop folder in PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -e .
patchloop --help
patchloop-extra config --help
```

For development, install the test and tooling dependencies with `python -m pip install -e '.[dev]'`.
The `.[full]` extra also installs optional execution backends.

!!! note "Changelog"

    Please see the [github release notes](https://github.com/SWE-agent/mini-swe-agent/releases) for recent changes.

!!! info "Upgrading to v2?"

    Check out our [v2 migration guide](advanced/v2_migration.md) for all the changes and how to update your code.

!!! example "Example Prompts"

    Try PatchLoop with these example prompts:

    - Implement a Sudoku solver in python in the `sudoku` folder. Make sure the codebase is modular and well tested with pytest.
    - Please run pytest on the current project, discover failing unittests and help me fix them. Always make sure to test the final solution.
    - Help me document & type my codebase by adding short docstrings and type hints.

## Models

!!! note "Models should be set up the first time you run `patchloop`"

    * If you missed the setup wizard, just run `patchloop-extra config setup`
    * For more information, please check the [model setup quickstart](models/quickstart.md).
    * If you want to use local models, please check this [guide](models/local_models.md).

    Tip: Please always include the provider in the model name, e.g., `anthropic/claude-...`.

!!! success "Which model to use?"

    We recommend using `anthropic/claude-opus-4-6-20260205` for most tasks.
    For openai models, we recommend using `openai/gpt-5.4` or `openai/gpt-5.4-mini`.
    You can check scores of different models at our [SWE-bench (bash-only)](https://swebench.com) leaderboard.
