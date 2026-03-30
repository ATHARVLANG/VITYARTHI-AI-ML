# Python Alarm Clock (Date & Time Based)

## OVERVIEW

This project is a **Python Alarm Clock** that allows users to set an alarm for a **specific date and time** in 12-hour format (AM/PM). When the current system date and time match the user input, the alarm is triggered with either a **sound file** or a **beep alert**.

---

##  Features

* Set alarm for a **specific date**
* Input time in **12-hour format (HH:MM AM/PM)**
* Option to choose:

  *  Play a music file
  *  Generate a beep sound
* Real-time clock checking using system time
* Simple and beginner-friendly implementation

---

##  Requirements

* Python 3.x
* Required modules:

  * `datetime` (built-in)
  * `playsound` (for music option)
  * `winsound` (for beep option, works only on Windows)

Install the optional library:

```bash
pip install playsound
```

---

##  Project Structure

```
alarm-clock/
│
├── alarm.py        # Main Python script
├── audio.wav       # Sound file (used if music option is selected)
└── README.md       # Documentation
```

---

##  How to Run

1. Save the code in a file named `alarm.py`
2. Place an audio file named `audio.wav` in the same folder (if using music)
3. Open terminal or command prompt
4. Run the program:

```bash
python alarm.py
```

---

##  User Inputs

### 1. Enter Date

```text
Enter the date on which you want to set the alarm:
```

* Format: **DD** (e.g., `30`)

### 2. Enter Time

```text
Enter the time of alarm to be set in HH:MM,AM/PM format:
```

* Example: `07:30,AM`

### 3. Choose Alert Type

```text
Enter m for music or b for beep sound:
```

### 4. (If Beep Selected)

* Duration (in seconds)
* Frequency (e.g., 500)

---

##  Code Explanation

* `datetime.now()` → Gets current system date and time
* `strftime('%I')` → Extracts hour (12-hour format)
* `strftime('%M')` → Extracts minutes
* `strftime('%p')` → Extracts AM/PM
* Compares current values with user input
* Triggers alarm when all values match

---

##  Alarm Behavior

###  Music Mode (`m`)

* Plays `audio.wav` using `playsound`

###  Beep Mode (`b`)

* Uses `winsound.Beep(frequency, duration)`
* Works only on Windows OS

---

##  Important Notes

* Time must be entered exactly in the format: **HH:MM,AM/PM**
* Date must match system date format (**DD**)
* Keep the program running until alarm triggers
* `winsound` will not work on macOS/Linux
* Ensure `audio.wav` file exists in the same directory

---

##  Limitations

* Supports only **single alarm**
* No snooze feature
* No GUI (command-line only)
* Date input only considers **day**, not month/year

---

##  Future Improvements

* Add **full date support (DD/MM/YYYY)**
* Create **GUI using Tkinter**
* Add **multiple alarms**
* Implement **snooze button**
* Cross-platform sound support

---

##  License

This project is open-source and free to use for educational purposes.

---

##  Acknowledgement

This project is a great example for beginners learning:

* Time handling in Python
* Conditional logic
* User input processing
