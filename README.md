# lmstudio-open-interpreter-launcher
A Bash script to launch Open Interpreter with models from LM Studio, including model selection, error handling, and environment auto-setup.
LM Studio Open Interpreter Launcher

A simple Bash launcher that connects LM Studio
 to Open Interpreter
, allowing you to run system commands directly through AI models loaded in LM Studio.

This script helps you quickly list loaded models, select one, and launch Open Interpreter with the right environment variables—without manually copying API settings every time.

✨ Features

Automatic connection check
Verifies if LM Studio’s API is reachable before starting.

Model state detection
Uses LM Studio’s native API to list only loaded LLM models (ignores embeddings).

Interactive menu or CLI argument

Run with no args → menu of loaded models.

Run with a number arg → auto-select that model.

Guided error handling
If no models are loaded, it shows all available models and steps to load one.

Direct Open Interpreter launch
Sets OPENAI_API_BASE and OPENAI_API_KEY for LM Studio, then starts Open Interpreter with the selected model.

Safe defaults for Linux commands
Configured to prefer Bash/Linux commands for file operations and system tasks.

🛠️ Prerequisites

Before using this launcher, make sure you have:

LM Studio running locally with its API enabled.

Example in script: http://192.168.7.200:1234

LM Studio dashboard (GUI): http://192.168.7.200:5678

At least one model loaded in LM Studio

Load via the "My Models" tab in the LM Studio GUI.

Open Interpreter installed globally

pip install open-interpreter


Python 3 (for JSON parsing in the script).

curl (used to query LM Studio API).

🚀 Usage

Clone the repo:

git clone https://github.com/prathzzxoxo/lmstudio-open-interpreter-launcher.git
cd lmstudio-open-interpreter-launcher
chmod +x launch_interpreter.sh


Start LM Studio and load at least one model.

Run the launcher:

./launch_interpreter.sh


You’ll see a list of loaded models to choose from.

Or skip the menu with a number:

./launch_interpreter.sh 1


Open Interpreter will launch with the selected model:

🚀 Launching Open Interpreter with model: gemma-7b
📝 Commands will be executed through the AI model
💡 Type 'exit' or Ctrl+C to quit
