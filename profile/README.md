# Pitchmy

## Setup
```
mkdir pitchmy
cd pitchmy
git clone https://github.com/Pitchmy/autopitch.git
git clone https://github.com/Pitchmy/agent-mentor-persona.git
git clone https://github.com/Pitchmy/agent-user-persona.git
```

## Prepare for Pitch Deck
```
mkdir autopitch/work
```

Please place your pitch deck(pdf, md or txt file) to "work" directory.

## Run
```
cd autopitch
claude
```

```
type: Can you review my pitch deck using autopitch? I've placed it in the work directory.

> 1. Questions
type: autopitch will some questions to you. Please answer it(you can skip all of answers for test).

> 2. Iteration count
type: d
```

## Check the Result
1. Read the result in your terminal.
2. Open `work/{project}/results/diff_report.md`.

## Add Personas
By default, no actual persona is registered, so the accuracy isn’t very good.

- To add a Mentor Persona: [agent-mentor-persona](https://github.com/Pitchmy/agent-mentor-persona)
- To add a User Persona: [agent-user-persona](https://github.com/Pitchmy/agent-user-persona)

For either one, just ask Claude, “I want to add a Persona,” and Claude will show you how.