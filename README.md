# Basic-Keylogger
# Keylogger

This is a comprehensive keylogger that records keystrokes, timestamps, and provides detailed analysis and visualization of keystroke patterns.

## Features

- **Real-Time Logging**: Logs keystrokes in real-time to a file and the console.
- **Customizable Logging File**: Allows the user to specify the logging file.
- **Keystroke Frequency Analysis**: Analyzes and logs the frequency of keystrokes.
- **Keystroke Duration Analysis**: Logs the duration between keystrokes.
- **Error Handling**: Improved error handling to ensure robustness.
- **Graceful Shutdown**: Saves all data and performs analysis before exiting.
- **Thread-Safe Operations**: Ensures all operations are thread-safe.
- **Customizable Logging Format**: Allows the user to customize the logging format.
- **Keystroke Statistics**: Provides detailed statistics on keystroke patterns.
- **Keystroke Visualization**: Visualizes keystroke patterns using matplotlib.

## Installation

1. **Install the required libraries**:
   ```bash
   pip install pynput matplotlib
Run the keylogger:
python keylogger.py
Usage
The keylogger will start recording keystrokes and logging them to keylogger.log.
Press the ESC key to stop the keylogger and save the recorded keystrokes to keystrokes.txt.
The keylogger will also perform frequency and duration analysis and visualize the keystroke patterns.
Customization
Logging File: Modify the logging.basicConfig call to specify a different logging file.
Logging Format: Customize the logging format by modifying the format parameter in logging.basicConfig.
Example
# Example of customizing the logging file and format
logging.basicConfig(filename='custom_keylogger.log', level=logging.DEBUG, format='%(asctime)s - %(message)s')
Notes
Ensure you have the necessary permissions to run the keylogger, especially in a multi-user environment.
The keylogger uses matplotlib for visualization, which requires a graphical environment.
License
This project is open-source and available under the MIT License.
