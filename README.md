# Talking Dog: a Furhat social robot skill

A conversational social agent for the [Furhat](https://furhatrobotics.com/) robot, built during a Sheffield Undergraduate Research Experience (SURE) scholarship at the University of Sheffield (2024). The project received special recognition for research skills.

The robot plays Bouncer, a pug who can speak English. Replies come from an OpenAI language model, and the robot adds dog gestures and sounds (barking, panting, sniffing, growling) and looks away naturally while speaking.

<img src="docs/furhat-pug.jpg" alt="Talking Dog running on a Furhat robot, with a pug face projected onto the head" width="400">

An earlier part of the project explored a more convincing dog voice, using a linear predictive coding (LPC) source-filter model built in Pure Data. It did not produce a usable result, so the final skill uses Furhat's standard text-to-speech.

You'll need to add your own OpenAI API key in `src/main/kotlin/furhatos/app/talkingdog/flow/chatbot/openai.kt`.

## Notes

- This project is old, so various things may no longer be up to date.
- Based on Furhat's OpenAI chatbot template skill.
