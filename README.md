# Emma: An AI Assistant Implementation

## Overview
Emma is an AI assistant optimized for personal tasks and system automation. It can interact with the user through both voice and text commands, providing assistance with various functionalities like date and time, reminders, scheduling of events, controlling application processes, adjusting volume settings, searching local files, obtaining weather information, and offering system status updates.

## Requirements
- Python 3.x
- Additional dependencies listed in the project's `requirements.txt` file

## Installation
1. Clone the repository:
```bash
git clone https://github.com/BeyonderLimit/emma AI
```
2. Navigate to the cloned directory:
```bash
cd emma
```
3. Install the required Python packages using pip:
```bash
pip install -r requirements.txt
```

## Configuration

- **Text Only Mode**: To run Emma in text-only mode, use the `--text-only` argument when starting the utility script.

### Running Emma
1. Execute the main script:
```bash
python emma.py
```
2. Start with a greeting and wait for your commands.

## Features
- **Speech Recognition and Text Generation**: Emma can both recognize voice commands and generate artificial speech.
  - **Voice Input**: Use your microphone to give voice instructions, or simply type to communicate.
  - **Text Output**: For commands like setting reminders or scheduling, you can provide the details through a text command.

### Core Functions
- **Command Parsing**: The `parse_command` function divides the input string into a handler name and parameters.
- **Utility Modules Integration**
  - `core.help_utils`: Provides lists of available commands and general system information.
  - `core.scheduler`: Handles scheduling based on users' preferences.
  - `core.app_launcher`: Manages application launches and exits.
  - `core.audio_control`: Controls audio volume, including mute and unmutting. 

### Commands
- **General Greetings**:
  - greet_user: greets the user with a message.
  - check_status: provides information about Emma's current status.

- **Time and Date**:
  - get_time: returns the current time.
  - get_date: displays the current date.

- **System Utilities**:
  - get_disk_space: reports on disk usage.
  - list_current_files: lists files in the current directory.

- **Reminders**:
  - add_reminder: adds a reminder for future events or actions.
  - get_reminders: retrieves all reminders set.
  - clear_all_reminders: clears all existing reminders.

- **Application Control**:
  - launch_app: opens specified applications.
  - close_application: closes specified applications.

- **Volume Control**:
  - set_volume_percentage: adjusts the volume level by a percentage.
  - adjust_volume_direction: increases or decreases the volume based on a predefined direction.
  - adjust_volume_by_step: changes the volume by a fixed amount (default is 1).
  - mute_volume: completely hides audio output from Emma's device.
  - unmute_volume: re-enables audio output fromEmma.

- **Weather**: This feature provides real-time weather information, which is only available when Emma runs in offline mode. If you do not have an internet connection, responses will indicate that.

- **Exit Command**: To end the conversation and exit Emma, use `exit_emma`.

## Usage
1. Start Emma with optional text-only mode:
   ```bash
   python emma.py --text-only
   ```
2. Start Emma in voice mode by just executing:
   ```bash
   python emma.py
   ```

3. Use voice commands for text-based interaction:
   - Say "greet user" to start a conversation.
   - Speak commands such as "add reminder in 10 minutes for dinner" or "close application for email".

4. Manually interact using your microphone or typing the command directly.

## Contributing
- Provide feedback and suggestions on the GitHub repository issues page.
- Improve documentation by adding more information, examples, and code comments.
- Write unit tests and update existing tests to enhance the test coverage.

This comprehensive guide covers all aspects of Emma's design and usage, ensuring a clear understanding of its features, functionalities, and how to integrate it into various applications.
