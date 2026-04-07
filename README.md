# DayStack Releases

Public release hub for the DayStack Android app.

DayStack is a student productivity app built with Flutter for Android. It helps students manage timetable, attendance, tasks, habits, reminders, and daily progress in one offline-first app.

## Download

Download the latest Android builds from the Releases section of this repository:

- Universal APK: works on most Android devices
- ARM64 APK: smaller and optimized for most modern phones

## Current App Highlights

- Dashboard with attendance, schedule, tasks, and habits overview
- Weekly timetable with classes, breaks, and holidays
- Attendance tracking with target-based insights
- Tasks with deadlines and reminders
- Habits with streaks and reminder support
- XP and level system
- Backup and restore

## App Preview

### Dashboard

![Dashboard](docs/preview/dashboard.jpeg)

### Timetable

![Timetable](docs/preview/timetable.jpeg)

### Attendance

![Attendance Insight](docs/preview/attendance_insight.jpeg)

### Tasks

![Tasks](docs/preview/tasks.jpeg)

### Habits

![Habits](docs/preview/habit.jpeg)

### Profile

![Profile](docs/preview/profile.jpeg)

### Settings

![Settings](docs/preview/settings.jpeg)

## Timetable JSON Import Prompt

Use the following prompt with ChatGPT or any AI tool when you want to convert a timetable image, PDF, screenshot, or raw text into DayStack-compatible JSON.

### Prompt

```text
Convert the timetable I provide into a clean JSON array for direct import into the DayStack app.

Important requirements:

1. Output only valid JSON.
2. The output must be a JSON array.
3. Do not include markdown, code fences, notes, explanations, comments, or extra text.
4. Each item must represent exactly one timetable entry.
5. Use 24-hour time format only, exactly as HH:mm.
6. Preserve the exact schedule order for each day.
7. Do not merge separate classes into one entry.
8. If there is a real gap such as lunch, break, recess, interval, or free period, include it as a separate entry.
9. If there is no explicit class during a visible gap and the timetable clearly shows a break, mark it as a break entry.
10. Make sure start and end times are accurate and non-overlapping.
11. Never invent time values. If a time is unclear, infer it only from the timetable grid or surrounding period structure.
12. Make sure adjacent entries create a perfect continuous schedule whenever the timetable shows continuous periods.
13. If a teacher name is present, include it.
14. If a room is present, include it.
15. If an entry is a break, lunch, recess, interval, or free period, set `"type": "break"`.
16. For break entries, keep the visible label inside `"subject"` so the DayStack importer preserves the label.
17. Use full weekday names only:
   Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday
18. If the source uses abbreviations like Mon or Thu, convert them into full weekday names.
19. Do not output null fields. Omit missing optional fields.
20. Subject names must be clean, short, and human-readable.

Required JSON structure for each entry:

For normal classes:
{
  "subject": "Mathematics",
  "day": "Monday",
  "start": "09:00",
  "end": "10:00",
  "room": "Room 101",
  "teacher": "Dr. Sharma"
}

For breaks:
{
  "subject": "Lunch Break",
  "day": "Monday",
  "start": "12:00",
  "end": "12:30",
  "type": "break",
  "color": "#FF9800"
}

Rules for color:
- Use `#FF9800` for lunch or generic break unless a better visible label suggests another break color.

Validation rules before final output:
- Every object must include:
  - "subject"
  - "day"
  - "start"
  - "end"
- Time format must always be HH:mm
- Start time must always be earlier than end time
- Day names must be full names
- Break rows must include `"type": "break"`
- Output must be directly parsable JSON

Now convert the timetable into this exact JSON format.
```

## JSON Example

```json
[
  {
    "subject": "Mathematics",
    "day": "Monday",
    "start": "09:00",
    "end": "10:00",
    "room": "Room 101",
    "teacher": "Dr. Sharma"
  },
  {
    "subject": "Physics",
    "day": "Monday",
    "start": "10:00",
    "end": "11:00",
    "room": "Lab 2",
    "teacher": "Prof. Rao"
  },
  {
    "subject": "Lunch Break",
    "day": "Monday",
    "start": "11:00",
    "end": "11:30",
    "type": "break",
    "color": "#FF9800"
  }
]
```

## Install

1. Download the latest APK from Releases.
2. Open it on your Android phone.
3. Allow install from unknown sources if Android asks.
4. Install and open DayStack.

## Notes

- This repository is for public app releases only.
- Source code lives in the main DayStack development repository.
