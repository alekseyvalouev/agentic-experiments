# Discord Bot for AI Agent Experiment Management

## Project Overview

This project implements a Discord bot that wraps an AI agent to manage and execute experiments on a remote server. The bot provides an intuitive interface for running experiments and generating visualizations through natural language commands. Users interact with the bot using plaintext commands (e.g., "run dinov2 on imagenet for 10 epochs"), and the bot automatically infers experiment parameters, generates appropriate commands, and updates the experiment spreadsheet. The spreadsheet is maintained automatically by the bot and is read-only for users (intended primarily for viewing past experiments for presentations or analysis).

## Core Components

### 1. Discord Bot Interface
- **Discord Bot Client**: Handles user interactions via Discord messages
- **Message Handler**: Processes plaintext commands from users
- **Command Parser**: Interprets natural language requests for experiments/visualizations
- **Approval System**: Presents generated commands for user approval before execution
- **Status Updates**: Provides real-time feedback on experiment execution

### 2. AI Agent Core
- **Natural Language Understanding**: Interprets user commands and extracts experiment parameters
- **Clarification Engine**: Asks follow-up questions when experiment details are ambiguous
- **Command Generator**: Constructs appropriate command-line commands based on configuration and user input
- **Context Manager**: Maintains conversation context and experiment history

### 3. Configuration Management
- **Configuration Parser**: Reads and validates configuration files
- **Experiment Registry**: Loads and indexes experiment definitions from spreadsheet
- **Parameter Validator**: Ensures experiment parameters match expected schema
- **Spreadsheet Writer**: Automatically updates spreadsheet with new experiments and their status

### 4. Remote Server Integration
- **SSH/Remote Connection Handler**: Manages secure connections to remote server
- **Command Executor**: Executes approved commands on remote server
- **Output Monitor**: Tracks experiment progress and captures outputs
- **File Transfer Manager**: Handles file transfers if needed (configs, results, etc.)

### 5. Experiment Management
- **Experiment Runner**: Orchestrates experiment execution
- **ID Generator**: Automatically generates unique experiment IDs that match project run ID format
- **Parameter Inference**: Extracts experiment parameters from natural language (model, dataset, epochs, etc.)
- **Output Directory Manager**: Manages experiment output directories
- **Status Tracker**: Monitors experiment lifecycle and updates spreadsheet
- **Spreadsheet Updater**: Writes new experiments to spreadsheet with generated IDs, names, and parameters

### 6. Visualization Automation
- **Visualization Command Generator**: Creates commands for visualization tools
- **Parameter Mapper**: Maps experiment results to visualization parameters
- **Output Handler**: Manages visualization outputs

## Configuration File Structure

The configuration file (e.g., `config.yaml` or `config.json`) should contain:

```yaml
# Experiment Configuration
experiments:
  # Command line template for experiment class
  command_template: "python experiment.py --id {experiment_id} --params {params} --output {output_dir}"
  
  # Base output directory
  base_output_dir: "/path/to/experiments/output"
  
  # Experiment class command line arguments schema
  experiment_args:
    - name: "learning_rate"
      type: "float"
      default: 0.001
    - name: "batch_size"
      type: "int"
      default: 32
    - name: "epochs"
      type: "int"
      default: 100
    # ... additional arguments

# Visualization Configuration
visualization:
  # Command line template for visualization tools
  command_template: "python visualize.py --experiment_id {experiment_id} --output {output_dir} --type {viz_type}"
  
  # Base output directory for visualizations
  base_output_dir: "/path/to/visualizations"
  
  # Visualization tool command line arguments schema
  viz_args:
    - name: "type"
      type: "string"
      options: ["plot", "heatmap", "comparison"]
    - name: "metrics"
      type: "list"
      default: ["loss", "accuracy"]
    # ... additional arguments

# Spreadsheet Configuration
spreadsheet:
  # Path to experiment spreadsheet (CSV, Excel, or Google Sheets)
  path: "/path/to/experiments.csv"
  
  # Column mappings
  columns:
    id: "run_id"              # Must match project run IDs
    name: "experiment_name"    # Human-readable name
    parameters: "parameters"   # JSON or key-value pairs
    status: "status"           # Optional: track experiment status
    notes: "notes"             # Optional: additional notes

# Remote Server Configuration
remote_server:
  host: "user@remote-server.com"
  port: 22
  # Authentication method (key-based or password)
  auth:
    type: "ssh_key"  # or "password"
    key_path: "~/.ssh/id_rsa"
    # password: "..."  # if using password auth
  
  # Working directory on remote server
  working_dir: "/path/to/project/on/remote"
  
  # Python environment (if needed)
  python_env: "/path/to/venv/bin/python"
```

## Spreadsheet Structure

The experiment spreadsheet is **automatically managed by the bot**. Users should not manually edit it (except for viewing past experiments for presentations or analysis). The bot will create and update entries automatically.

The spreadsheet should contain at minimum:

| run_id | experiment_name | parameters | status | notes |
|--------|----------------|------------|--------|-------|
| exp_001 | dinov2_imagenet_10epochs | {"model": "dinov2", "dataset": "imagenet", "epochs": 10} | completed | Auto-generated |
| exp_002 | resnet50_cifar10_50epochs | {"model": "resnet50", "dataset": "cifar10", "epochs": 50} | running | Auto-generated |
| ... | ... | ... | ... | ... |

**Requirements:**
- `run_id`: Automatically generated by bot, must match project run ID format
- `experiment_name`: Auto-generated human-readable name based on inferred parameters
- `parameters`: JSON string containing all experiment parameters inferred from user command
- `status`: Automatically updated (pending → running → completed/failed)
- Additional columns optional but recommended for tracking

## Bot Functionality

### Experiment Execution Flow

1. **User Command**: User sends plaintext message (e.g., "run dinov2 on imagenet for 10 epochs")
2. **Natural Language Understanding**: Bot uses AI agent to infer:
   - Model/experiment class (e.g., "dinov2")
   - Dataset (e.g., "imagenet")
   - Key parameters (e.g., epochs=10)
   - Any other relevant parameters from context
3. **Clarification**: If information is missing or ambiguous:
   - Bot asks specific questions (e.g., "What batch size should I use?" or "Which learning rate?")
   - User provides answers
   - Process repeats until sufficient information is gathered
4. **Experiment ID Generation**: Bot generates unique experiment ID matching project run ID format
5. **Experiment Name Generation**: Bot creates human-readable name from inferred parameters
6. **Command Generation**: Bot generates command using:
   - Configuration file templates
   - Inferred parameters
   - Generated experiment ID
   - Default values from config for unspecified parameters
7. **Approval**: Bot presents command for user approval:
   ```
   I'll run: dinov2 on imagenet for 10 epochs
   Generated command:
   python experiment.py --id exp_042 --model dinov2 --dataset imagenet --epochs 10 --output /experiments/output/exp_042
   
   Approve? (yes/no)
   ```
8. **Execution**: Upon approval:
   - Bot creates entry in spreadsheet with generated ID, name, and parameters
   - Command is executed on remote server
   - Bot provides status updates
   - Spreadsheet is updated with status changes (pending → running → completed/failed)
   - Results are reported back to user

### Visualization Flow

Similar to experiment flow:
1. User requests visualization in natural language (e.g., "Create a plot for the dinov2 imagenet experiment" or "Visualize exp_042")
2. Bot identifies experiment (by ID, name, or inferred from description)
3. Bot asks clarifying questions if needed (visualization type, metrics, etc.)
4. Command is generated and presented for approval
5. Visualization is generated on remote server
6. Results are shared with user

## Technical Requirements

### Dependencies
- **Discord.py**: Discord bot framework
- **OpenAI API / LLM**: For natural language understanding and command generation
- **Paramiko / Fabric**: For SSH/remote server communication
- **Pandas**: For spreadsheet parsing
- **PyYAML / JSON**: For configuration file parsing
- **asyncio**: For asynchronous operations

### Project Structure

```
.
├── README.md
├── config.yaml                 # Main configuration file
├── requirements.txt            # Python dependencies
├── bot/
│   ├── __init__.py
│   ├── discord_client.py      # Discord bot client
│   ├── message_handler.py     # Message processing
│   └── command_parser.py      # Natural language parsing
├── agent/
│   ├── __init__.py
│   ├── ai_agent.py            # AI agent core
│   ├── clarification.py       # Question generation
│   └── command_generator.py   # Command construction
├── config/
│   ├── __init__.py
│   ├── config_loader.py       # Configuration parsing
│   ├── spreadsheet_loader.py  # Spreadsheet reading
│   └── spreadsheet_writer.py   # Spreadsheet updating
├── remote/
│   ├── __init__.py
│   ├── ssh_client.py          # SSH connection handler
│   ├── command_executor.py    # Remote command execution
│   └── file_manager.py        # File transfer utilities
├── experiments/
│   ├── __init__.py
│   ├── experiment_runner.py   # Experiment orchestration
│   ├── id_generator.py        # Automatic ID generation
│   ├── parameter_inference.py # Natural language parameter extraction
│   └── name_generator.py      # Human-readable name generation
├── visualization/
│   ├── __init__.py
│   └── viz_generator.py       # Visualization command generation
└── utils/
    ├── __init__.py
    └── logger.py              # Logging utilities
```

## Setup Instructions

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure Discord Bot**:
   - Create Discord application and bot
   - Obtain bot token
   - Set bot token as environment variable: `DISCORD_BOT_TOKEN`

3. **Configure Remote Server Access**:
   - Set up SSH key authentication
   - Update `config.yaml` with remote server details

4. **Prepare Configuration File**:
   - Create `config.yaml` with experiment and visualization settings
   - Create empty experiment spreadsheet with required column headers (bot will populate it)

5. **Run Bot**:
   ```bash
   python -m bot.discord_client
   ```

## Usage Examples

### Running a New Experiment (Natural Language)
```
User: run dinov2 on imagenet for 10 epochs
Bot: I'll run dinov2 on imagenet for 10 epochs. 
     What batch size should I use? (default: 32)
User: 64
Bot: What learning rate? (default: 0.001)
User: use default
Bot: Generated command:
     python experiment.py --id exp_042 --model dinov2 --dataset imagenet --epochs 10 --batch_size 64 --lr 0.001 --output /experiments/output/exp_042
     
     Experiment will be saved as: dinov2_imagenet_10epochs
     Approve? (yes/no)
User: yes
Bot: Creating experiment entry in spreadsheet...
Bot: Executing on remote server...
Bot: Experiment exp_042 (dinov2_imagenet_10epochs) started. Status: running
Bot: ✅ Experiment exp_042 completed successfully!
```

### Running with All Parameters Specified
```
User: run resnet50 on cifar10 for 50 epochs with batch size 128 and learning rate 0.01
Bot: I'll run resnet50 on cifar10 for 50 epochs with batch_size=128 and lr=0.01.
     Generated command:
     python experiment.py --id exp_043 --model resnet50 --dataset cifar10 --epochs 50 --batch_size 128 --lr 0.01 --output /experiments/output/exp_043
     
     Experiment will be saved as: resnet50_cifar10_50epochs
     Approve? (yes/no)
User: yes
Bot: Executing...
```

### Running Existing Experiment by Reference
```
User: run the dinov2 imagenet experiment again
Bot: Found previous experiment exp_042 (dinov2_imagenet_10epochs). 
     Should I use the same parameters? (yes/no)
User: yes
Bot: Generated command:
     python experiment.py --id exp_044 --model dinov2 --dataset imagenet --epochs 10 --batch_size 64 --lr 0.001 --output /experiments/output/exp_044
     Approve?
User: yes
Bot: Executing...
```

### Visualization
```
User: create a plot for the dinov2 imagenet experiment
Bot: Found experiment exp_042 (dinov2_imagenet_10epochs).
     What type of visualization? (plot/heatmap/comparison)
User: plot
Bot: Generated visualization command:
     python visualize.py --experiment_id exp_042 --type plot --output /visualizations/exp_042
     Approve?
User: yes
Bot: Generating visualization...
```

## Future Enhancements

- Experiment queue management
- Parallel experiment execution
- Automatic result notifications
- Experiment comparison tools
- Integration with experiment tracking systems (MLflow, Weights & Biases)
- Webhook support for experiment completion
- Dashboard for experiment monitoring

