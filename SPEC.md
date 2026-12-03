# Nambi Vaanga Saaptu Ponga

**One-line pitch:** A one-phone app for Sanjay that spots his free lunch gap and counts his weekly lunches so he stops forgetting lunch.

## 1. The person and the problem

**Person:** Sanjay, our friend who juggles hostel or travel, classes, and sports every day.

**Pain:** He forgets to eat lunch a few times every week, and it last happened yesterday.

## 2. When and where they use it

On his phone, before or between classes, with just a few seconds to check his day.

## 3. Features (most important first)

1. Automatically spots his free lunch gap between classes and sports.
2. Counts how many lunches he ate or missed this week.

## 4. The story of use

1. Sanjay is on his phone before or between classes, with just a few seconds to check his day.
2. He adds today's classes and sports times.
3. The app finds and shows his free lunch gap.
4. After he eats lunch, he marks lunch as eaten.
5. The app updates how many lunches he ate or missed this week.

## 5. What the app remembers

His customizable schedule items (sample: Maths, Physics, Chemistry, with times) and his weekly lunch count (lunches eaten and lunches missed).

## 6. Checks

**Check 1: Find the free lunch gap**
- Start: In an empty app, add Maths from 10:00 to 12:00 and Physics from 1:00 to 3:00.
- Do: Save the schedule.
- See: The app shows a free lunch gap from 12:00 to 1:00.

**Check 2: Count lunches eaten this week**
- Start: Open an empty app (weekly count starts at 0 eaten, 0 missed).
- Do: Tap Ate Lunch.
- See: The weekly count shows 1 eaten and 0 missed.

**Check 3: Empty class name (edge case)**
- Start: Open an empty app.
- Do: Leave the class name box empty and tap Add.
- See: The app shows "Type a class name" and does not add an empty class.

## 7. Edge cases

- If the class name box is empty when tapping Add, the app shows "Type a class name" and does not add it.
- If the end time is earlier than the start time, the app shows "Check your times".
- If the whole day is full with no free gap, the app shows "No free lunch gap today".

## 8. Look and feel

calm

## 9. Not doing

- No login.
- No sharing with friends.
- No alerts when closed.

## 10. Later

- Reminder notifications when the app is closed.
