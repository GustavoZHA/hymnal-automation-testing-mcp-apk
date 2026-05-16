# Hymnal Automation Testing APK

## Overview

This project repository currently contains:
- `.env` for environment variables
- `prompts/` for YAML workflow definitions
- `page_objects/` (currently empty)
- `.venv/` Python virtual environment with installed dependencies

The executable runner is available through the virtual environment scripts. The repository does not contain a separate top-level `requirements.txt` or Python source package outside `.venv`.

## Required Environment Variables

Add or update these values in `.env` before running:

```env
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4o-mini
AWS_ACCESS_KEY_ID=your_aws_access_key_id
AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
AWS_REGION=us-east-1
BEDROCK_MODEL_ID=anthropic.claude-3-5-haiku-20241022-v1:0
APPIUM_URL=http://localhost:4723
AUTOMATION_TIMEOUT=30
MAX_RETRIES=3
SCREENSHOTS_DIR=./screenshots
```

Note: The runner script loads `.env` automatically using `python-dotenv`.

## Setup

1. Open PowerShell and navigate to the repository root:

```powershell
Set-Location -Path 'F:\GitHubCode-GutavoZHA\hymnal-automation-testing-apk'
```

2. Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

3. Confirm the `.env` file contains the required variables.

4. Make sure Appium is running if your workflow uses Appium:

```powershell
# Example Appium local server URL
Start-Process "http://localhost:4723"
```

(Or start Appium through the method you normally use.)

## Execution Command

Run a workflow YAML file with the installed runner:

```powershell
.\.venv\Scripts\appium-mcp-run-yaml.exe .\prompts\menu.yml
```

If the virtual environment is activated, you can also use the `appium` command directly:

```powershell
# After activating .venv\Scripts\Activate.ps1
appium
```

Use the chatbot launcher for an interactive workflow menu:

```powershell
# After activating .venv\Scripts\Activate.ps1
appium-mcp-chatbot
```

This command loads `.env` automatically and starts a guided CLI session. It asks for:
- platform ([ios/android])
- Android version
- Device name/ID
- App package
Note: The app should be running in emulator

Then it shows the main menu with options:
- `1` - Explore app & generate page objects
- `2` - Generate test scripts
- `3` - Run generated tests
- `4` - Exit

Example interactive session:

```powershell
(.venv) PS F:\GitHubCode-GutavoZHA\hymnal-automation-testing-apk> appium-mcp-chatbot
[chatbot] Loaded .env from: F:\GitHubCode-GutavoZHA\hymnal-automation-testing-apk\.env
Select platform [ios/android] (ios): android
Android version (13.0): 13
Device name/ID (emulator-5554): Pixel 8 Pro API 33
App package (com.example.ecommerce): com.pentecostal.himnarioprincipal

═══ MAIN MENU ═══
  1 - Explore & Generate Page Objects
  2 - Generate Test Scripts
  3 - Run Tests
  4 - Exit
Select option [1/2/3/4]: 2

📁 Select Prompts YAML File
Available YAML files:
  1. explore.yml
  2. menu.yml
Select file [1/2]: 1
```

This selects option `2` to generate test scripts, then chooses `explore.yml` as the prompts file.

Or, if you prefer to run directly with Python:

```powershell
python .venv\Lib\site-packages\run_yaml.py .\prompts\menu.yml
```

## Available Prompt Workflows

The repository includes these YAML workflows:
- `prompts\menu.yml`
- `prompts\explore.yml`

These files define screen-based workflows and device/app settings for automated testing.

## Important Notes

- `run_yaml.py` expects valid AWS credentials because the runner uses AWS Bedrock/AWS-related configuration.
- The default Appium URL is `http://localhost:4723`, and Android config values are read from environment variables and the YAML file.
- If you need a different YAML workflow, replace `menu.yml` with your desired YAML file path.
