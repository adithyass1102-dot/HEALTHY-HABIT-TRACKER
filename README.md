# HEALTHY-HABIT-TRACKER
import random

quotes = [
    "Small healthy steps today build a stronger tomorrow.\n \t \t By Dr. APJ Abdul Kalam",
    "A healthy mind cannot live in a sick body.\n \t \t By Swami Vivekananda",
    "Your habits today decide your health tomorrow.\n \t \t By Mahatma Gandhi"
]

print(" Welcome to the HEALTHY HABIT TRACKER! \n")
print("Here are some healthy habits you can track today:")

default_habits = [
    "Drink 8 glasses of water",
    "Exercise for 20 minutes",
    "Meditate for 5 minutes",
    "Eat at least 1 fruit",
    "Avoid junk food",
    "Walk 5000 steps",
    "Sleep early"
]

for i, h in enumerate(default_habits, 1):
    print(f"{i}. {h}")

choice = int(input("\nHow many of these habits do you want to track today? "))

habits = []
for i in range(choice):
    num = int(input(f"Enter habit number {i+1}: "))
    habits.append(default_habits[num - 1])

print("\nMark each habit as Done (Y) or Not Done (N):\n")

completed = 0
weak_habits = []

for h in habits:
    status = input(f"{h}: ").lower()
    if status == "y":
        completed += 1
    else:
        weak_habits.append(h)

percent = int((completed / len(habits)) * 100)

print("\n---------- HEALTH SUMMARY ----------")
print("Healthy Habits Completed:", completed, "/", len(habits))
print("Today's Health Score:", percent, "%")

if percent == 100:
    mood = "Excellent Health Mode "
elif percent >= 70:
    mood = "Good Health Mode "
elif percent >= 40:
    mood = "Average Health "
else:
    mood = "Poor Health "

print("Your Health Mood Today:", mood)

# Improved suggestions for each weak habit
suggestion_map = {
    "Drink 8 glasses of water": "Start with 3–4 glasses tomorrow.",
    "Exercise for 20 minutes": "Try 5 minutes of stretching instead.",
    "Meditate for 5 minutes": "Try 1 minute of deep breathing.",
    "Eat at least 1 fruit": "Start with half a fruit.",
    "Avoid junk food": "Reduce junk food quantity by half.",
    "Walk 5000 steps": "Walk just 1000 steps tomorrow.",
    "Sleep early": "Go to bed 15 minutes earlier."
}

if weak_habits:
    print("\nYour Weak Health Habits Today:")
    print(" Try an easier version tomorrow:")
    for w in weak_habits:
        print(f" '{w}' → {suggestion_map[w]}")
else:
    print("\n You completed all healthy habits! Excellent self-care!")

print("\n Health Motivation for You:")
print(random.choice(quotes))
