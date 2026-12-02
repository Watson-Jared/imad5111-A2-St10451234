# Virtual Pet App

![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?logo=androidstudio&logoColor=white)
![Min SDK](https://img.shields.io/badge/Min_SDK-28-blue)

A Tamagotchi-style Android app where you look after a virtual dog. Feed it, clean it and play with it to keep its happiness, cleanliness and hunger bars up, and watch the dog's picture change with each action.

Built for **IMAD5111 (Introduction to Mobile Application Development)**, Assessment 2, May 2024.

**Video demo:** https://youtu.be/bc6wl9orxWo

> **Note:** all of the code is on the **`master`** branch. The `main` branch only contains this README.
>
> ```bash
> git clone https://github.com/Watson-Jared/virtual-pet-app.git
> cd virtual-pet-app
> git checkout master
> ```

---

## How it works

The app has two screens.

**1. Welcome screen:** a greeting with a picture of the dog and a **Start** button.

**2. Pet screen:** the dog's picture, three status bars (**Happy**, **Clean** and **Hungry**) and three action buttons.

| Action | Picture shown | Bar set to full (100) | Bars reduced |
|---|---|---|---|
| **Feed** | Dog eating from a bowl | Hungry | Happy, Clean |
| **Clean** | Dog in the shower | Clean | Happy, Hungry |
| **Play** | Dog running outside | Happy | Clean, Hungry |

Every action tops up one need but lets the other two drop, so you have to keep balancing all three. A *Hungry* bar at 100 means the dog is fully fed.

When the pet screen opens, a random starting level between 20 and 49 is generated (`Random.nextInt(20, 50)`) and applied to all three bars. That same random amount is used to reduce the other bars on each action. All bars stay between 15 and 100.

## Features

- Two-screen navigation using an `Intent`.
- Three `ProgressBar`s that show the pet's status.
- Button click listeners (`setOnClickListener`) that update the bars.
- The dog's picture switches on each action by toggling `ImageView` visibility (`isVisible`).
- Randomised starting values with `kotlin.random.Random`.

## Tech stack

| | |
|---|---|
| Language | Kotlin |
| IDE | Android Studio |
| UI | XML layouts with ConstraintLayout and Material Components |
| Build | Gradle (Kotlin DSL) |
| Target | Min SDK 28 (Android 9), target SDK 34 |

## Project structure

```
app/src/main/
├── java/com/example/imada2/
│   ├── MainActivity.kt        # Welcome screen and Start button
│   └── secondscreen.kt        # Pet screen: bars, buttons and image switching
└── res/
    ├── layout/
    │   ├── activity_main.xml          # Welcome screen layout
    │   └── activity_secondscreen.xml  # Pet screen layout
    └── drawable/                      # Dog images (idle, eating, playing, bathing)
```

## Run it

**Requirements:** Android Studio and a device or emulator running Android 9 (API 28) or higher.

1. Check out the `master` branch.
2. Open the project folder in Android Studio and let Gradle sync.
3. Press **Run** and choose a device or emulator.

## Possible improvements

- Make the bars drop over time, so the pet needs attention even when you do nothing.
- Add a game-over or "sad pet" state when a bar hits its minimum.
- Generate a fresh random amount on each action instead of reusing the starting number.
- Rename the **Hungry** label to **Fed** or **Full**, so a full bar reads as a good thing.
- Move the hard-coded text into `strings.xml`.

## References

- [How can I get a random number in Kotlin](https://stackoverflow.com/questions/45685026/how-can-i-get-a-random-number-in-kotlin) (Stack Overflow)
- [How to set visibility in Kotlin](https://stackoverflow.com/questions/49402001/how-to-set-visibility-in-kotlin) (Stack Overflow)
- [ProgressBar in Kotlin](https://www.geeksforgeeks.org/progressbar-in-kotlin/) (GeeksforGeeks)

## Author

**Jared Watson**, Computer and Information Sciences student, Emeris (IIE MSA)
[LinkedIn](https://www.linkedin.com/in/jared-watson-704426317/) · [GitHub](https://github.com/Watson-Jared)
