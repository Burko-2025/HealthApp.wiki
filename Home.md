# HealthApp Wiki

## Overview

HealthApp is a Java console application designed to help users track their fitness and nutrition. It records daily meals, exercise, calorie intake, and calculates net calories against daily goals. It also stores user logs for long-term tracking and analysis.

## Features

* Track individual users.
* Track daily meals with calories.
* Log exercises and calories burned.
* Automatically suggest daily calorie goals based on age, sex, weight, height, and activity level.
* Daily summary with net calories and message based on goal achievement.
* Monthly progress summary with total calories and weight trends.
* View weight trend over time.
* Save and load data automatically using serialized files.
* Maintains logs for up to 365 days.

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Burko-2025/HealthApp.git
```

2. Navigate to the project folder:

```bash
cd HealthApp
```

3. Compile the Java program:

```bash
javac HealthApp.java
```

4. Run the program:

```bash
java HealthApp
```

## Usage

* **Enter Daily Data:** Input meals, calories, and exercise details. Optionally, the app can suggest a calorie goal.
* **View Specific Day:** Display the full summary of a specific date.
* **View Monthly Progress:** Shows start/end weight, weight change, total calories eaten and burned per month.
* **View Weight Trend:** Displays all recorded weights over time and total change.
* **Save & Exit:** Saves logs to `health_logs.dat` and exits the program.

## Data Storage

* Uses Java serialization to save `DailyLog` objects.
* File: `health_logs.dat`.
* Automatically loads saved logs on program start.
* Maintains up to 365 daily logs.

## Contributor Guidelines

* Make sure to use meaningful commit messages.
* Ensure the code compiles before pushing.
* Use the existing structure of `DailyLog` and `HealthApp` classes.

## Future Enhancements

* Add graphical user interface (GUI) using JavaFX or Swing.
* Integrate charts to display weight and calorie trends.
* Add more granular exercise tracking with MET values.
* Include nutrition recommendations based on meals logged.
* Option to export data to CSV or Excel.

## License

This project uses the MIT License.

This is what the program looks like when its running:
<img width="2560" height="1440" alt="Screenshot 2025-08-17 at 2 15 17 PM" src="https://github.com/user-attachments/assets/ec00dadc-a7ab-4f58-a999-fad40ec93338" />
<img width="2560" height="1440" alt="Screenshot 2025-08-17 at 2 01 08 PM" src="https://github.com/user-attachments/assets/d8cc494a-dc99-4f2c-ac3c-fd08910eaf72" />
