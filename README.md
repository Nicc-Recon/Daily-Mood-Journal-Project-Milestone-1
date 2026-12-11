FILE_NAME = "my_journal.txt"

mood_points = {
    "happy": 90,
    "calm": 80,
    "okay": 60,
    "tired": 45,
    "sad": 30,
    "stressed": 25,
    "angry": 20,
}

tips = {
    "happy": "Write down what made you happy today so you can read it later.",
    "calm": "Enjoy the quiet moment and keep doing what helps you feel peaceful.",
    "okay": "Drink some water, stretch, and pick one easy thing to do.",
    "tired": "Take a break, rest your eyes, and try to sleep early tonight.",
    "sad": "Talk to a friend or family member, or do something gentle like listening to music.",
    "stressed": "Take 5 slow deep breaths and do one small task at a time.",
    "angry": "Step away for a few minutes, take deep breaths, and cool down before reacting.",
}


def load_entries():
    entries = []
    try:
        f = open(FILE_NAME, "r")
        for line in f:
            line = line.strip()
            if line != "":
                parts = line.split("|")
                if len(parts) == 3:
                    mood = parts[0]
                    points = int(parts[1])
                    note = parts[2]
                    entries.append({"mood": mood, "points": points, "note": note})
        f.close()
    except FileNotFoundError:
        pass
    return entries


def save_entries(entries):
    f = open(FILE_NAME, "w")
    for item in entries:
        clean_note = item["note"].replace("|", "/").replace("\n", " ")
        f.write(item["mood"] + "|" + str(item["points"]) + "|" + clean_note + "\n")
    f.close()


def show_tip(emotion):
    emotion = emotion.lower()
    if emotion in tips:
        print("Tip:", tips[emotion])
    else:
        print("Tip: Take a few deep breaths and talk to someone you trust.")


def get_sanity(entries):
    if len(entries) == 0:
        return 75
    total = 0
    for item in entries:
        total = total + item["points"]
    return total / len(entries)


def get_mental_state(entries, sanity):
    last_few = entries[-3:]
    moods_text = ""
    for item in last_few:
        moods_text = moods_text + item["mood"] + " "

    if sanity < 40:
        state = "Struggling (might crash soon if you don't rest)"
    elif sanity < 65:
        state = "Up and down"
    else:
        state = "Doing okay"

    return state, moods_text.strip()


def check_danger(sanity):
    if sanity < 40:
        print("DANGER ZONE! Your sanity score is low. Please rest and ask for help if you need it.")


entries = load_entries()

while True:
    print("\n--- Mood & Journal App ---")
    print("1. Add mood & journal entry")
    print("2. View past entries")
    print("3. Get coping tips")
    print("4. View summary")
    print("5. Exit")

    choice = input("Pick 1-5: ")

    if choice == "1":
        print("Moods:", ", ".join(mood_points.keys()))
        mood = input("How do you feel today? ").lower()
        note = input("Write your journal entry: ")

        if mood in mood_points:
            points = mood_points[mood]
        else:
            points = 50

        new_entry = {
            "mood": mood,
            "points": points,
            "note": note,
        }
        entries.append(new_entry)
        save_entries(entries)

        sanity = get_sanity(entries)
        state, recent = get_mental_state(entries, sanity)

        print("Entry saved!")
        print("Sanity average:", round(sanity, 1))
        print("Mental state:", state)
        show_tip(mood)
        check_danger(sanity)

    elif choice == "2":
        if len(entries) == 0:
            print("No entries yet.")
        else:
            count = 1
            for item in entries:
                print("\nEntry #" + str(count))
                print("Mood:", item["mood"], "| Points:", item["points"])
                print("Journal:", item["note"])
                count = count + 1

    elif choice == "3":
        feeling = input("What emotion do you feel? ")
        show_tip(feeling)

    elif choice == "4":
        if len(entries) < 3:
            print("Write at least 3 entries first to see a summary.")
        else:
            sanity = get_sanity(entries)
            state, recent = get_mental_state(entries, sanity)
            print("\n--- Summary ---")
            print("Total entries:", len(entries))
            print("Sanity average:", round(sanity, 1))
            print("Mental state:", state)
            print("Recent moods:", recent)
            check_danger(sanity)

    elif choice == "5":
        print("Bye! Saved in", FILE_NAME)
        break

    else:
        print("Please type 1, 2, 3, 4, or 5.") 
