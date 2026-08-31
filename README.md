# Drink Water Reminder App 💧

A simple Python desktop app that sends you periodic system notifications reminding you to stay hydrated, using the `plyer` library.

## Features

- Sends a native desktop notification every hour
- Also prints a friendly reminder to the console
- Runs continuously in the background
- Lightweight — just one dependency

## Requirements

- Python 3.x
- `plyer` library

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/Vishnuhikify/Drink-water-reminder-APP.git
   cd Drink-water-reminder-APP
   ```

2. Install the required module using pip:
   ```bash
   pip install plyer
   ```

## Usage

Run the script:
```bash
python main.py
```

Once running, the app will:
- Print `Please sip some water!` to the console
- Trigger a desktop notification titled **"Please drink some water"** with the message **"You need to drink some water"**
- Wait for 1 hour (`60 * 60` seconds), then repeat

To stop the app, press `Ctrl + C` in the terminal.

## Project Structure

```
Drink-water-reminder-APP/
│
├── main.py       # Main script that sends periodic hydration reminders
└── README.md
```

## How It Works

The script runs an infinite `while True` loop. On each iteration it:
1. Prints a reminder message to the console.
2. Uses `plyer.notification.notify()` to trigger a native OS notification.
3. Sleeps for 3600 seconds (1 hour) using `time.sleep()` before repeating.

## Future Improvements

- Make the reminder interval configurable (e.g., via command-line argument or config file)
- Add a way to gracefully start/stop the reminders (system tray icon)
- Track daily water intake and show a summary
- Package it as a standalone executable so it can run without a terminal open

## License

This project is open source and available for anyone to use and modify.
