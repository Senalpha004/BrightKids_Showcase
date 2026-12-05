# BrightKids

BrightKids is a 2024–2025 Software Development Group Project about everyday manners. Children choose a character and a theme, follow illustrated dialogue, then answer a multiple-choice question and see feedback. The Flutter app includes Space, Forest and Magical environments.

## My contribution · Senethma Hewavitharana

I worked on high-fidelity Figma prototypes and implemented Flutter interfaces. The four project archives cover the following parts of the child’s journey:

- **Character Selection.** I built a monster picker, name input and date selector. The Next button passes the chosen monster and entered name to a personalized welcome screen. Commits `03697252`, `81e0cb4b` and `d7248836` document this work.
- **Theme Selection.** I implemented the layout and reusable video-backed buttons for Space, Forest and Magical. Commit `6653d93f` changes the selector and button widget. In this standalone version, each choice has an empty callback.
- **Magical story and quiz.** I implemented the story screen, three-choice quiz, correct and incorrect feedback, and final page. The bundled apology question routes its first choice to positive feedback. Commits include `136842c8`, `fb5fdf1c`, `abf56417`, `a5bfad8d` and `39778029`.
- **Forest theme.** I also contributed to Forest, according to my project account. The supplied module implements a greeting story and quiz: choosing “Good morning” opens positive feedback. Its Dart files match the team branch, where the reviewed screen commits are attributed to Yohan. My specific Forest edits could not be independently identified.

My Figma contribution is self-reported. Individual frame ownership could not be verified. The integrated app, backend and AI components were team work.

## How it works

![Application components and story-generation service](architecture/overview.svg)

Flutter and Dart implement the interface and navigation. Firebase Authentication handles account access, while Cloud Firestore stores profile and theme data. The project also contains a Dart HTTP client, Python/Flask routes and an OpenAI Chat Completions integration for generating structured stories and quizzes. The reviewed Magical story and quiz screens use bundled content. A live generation request from those screens was not demonstrated.

## Story, quiz and answer feedback

These existing Android emulator captures show the team's Space theme. A child reads an apology story, chooses what Astro should say to Nova, and sees positive feedback. My verified implementation credits above refer to the Magical theme. I could not verify a runtime capture of that theme.

| Story | Quiz | Correct-answer feedback |
| --- | --- | --- |
| ![Space story dialogue](screenshots/space-story.png) | ![Three answers to the apology question](screenshots/space-quiz.png) | ![Good Job feedback with an astronaut](screenshots/space-feedback.png) |

Capture source: [Anthony Yohan Liyanage’s BrightKids showcase](https://github.com/yohanl3/BrightKids_Showcase).

## Screen examples from the team presentation

| Welcome | Forest story |
| --- | --- |
| ![Welcome screen with new and returning user choices](screenshots/welcome.png) | ![Forest characters greeting each other](screenshots/forest-story.png) |

These team presentation images have an undocumented capture method. They provide no independent evidence of runtime behaviour or individual Figma frame ownership.

## Verification and scope

All 27 Dart files under the four supplied lib directories match the corresponding group branches after line-ending normalization. Three distinct Android debug APKs were inspected statically. Forest contained no APK. The available root widget test checks a counter. It provides no evidence that the learning flow passes an automated test. The environment lacked an Android emulator and system image. The APKs were not run, and live Firebase and OpenAI services were not tested.

Developed by the BrightKids student team, including Senethma Hewavitharana and Anthony Yohan Liyanage. Artwork and media remain subject to their creators’ rights.
