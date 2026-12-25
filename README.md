# Personalised Tutor

An AI tutoring skill that chooses a teaching method based on your learning objective and adapts it as you show your reasoning.

> I can calculate simple and compound interest, but I keep choosing the wrong formula. Help me decide which one to use.

## Try it

Open [SKILL.md](personalised-tutor/SKILL.md) and select **Raw**. Copy the whole file, including the description at the top, into a new chat. Ask the assistant to follow it and add a goal like the one above. You can ask for an explanation, practise without hints, or move on at any time.

## Install the skill

Download and extract the repository using **Code → Download ZIP**. The [personalised-tutor](personalised-tutor/) folder contains the complete skill. Keep its name and the capital letters in `SKILL.md`.

| Assistant | Setup |
| --- | --- |
| [ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) | Where available, open **Plugins → Skills → Add → Upload from your computer**. Follow the upload prompt for the accepted format. |
| [Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) | Enable code execution. Zip the `personalised-tutor` folder with the folder itself at the top level. Choose **Plugins → Add → Upload plugin** and select that ZIP. |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | Copy the folder into `$HOME/.agents/skills/`. Invoke it with `$personalised-tutor` followed by your goal. |

These instructions follow the linked platform guides. Availability varies by account. Installation has yet to be tested across all three assistants.

## How the tutor adapts

The tutor identifies the skills your goal requires. It uses your recent work or a short task without hints to decide where to start. One problem can show whether you can choose a method, use it, and explain your answer.

Once the tutor knows where to start, it begins teaching. It checks other skills as they come up and adjusts the help you receive. If you ask for an explanation first, you get it straight away.

```mermaid
flowchart TD
    accTitle: How the tutor chooses what to do next
    accDescr: The tutor uses your goal, research, and prior work to choose a method. You try a new task without hints. Progress leads to less help. Difficulty prompts a closer look at the obstacle and the choice of method. Earlier results can inform a later lesson when the tutor can see them.
    A["Your goal"] --> D["Choose a teaching method"]
    B["Research evidence"] --> D
    C["Your work so far"] --> D
    D --> E["Guide, explain, or demonstrate"]
    E --> F["Try a new task without hints"]
    F -->|Making progress| G["Practise with less help"]
    F -->|Still stuck| H["Find the difficult step"]
    F -->|Goal reached| I["Move on"]
    G --> F
    H -->|Reassess the options| D
    I -.->|If available later| C
    style D fill:#116878,stroke:#116878,color:#fff
    style G fill:#216e39,stroke:#216e39,color:#fff
    style H fill:#895600,stroke:#895600,color:#fff
    style I fill:#216e39,stroke:#216e39,color:#fff
```

Suppose you can calculate both simple and compound interest but keep choosing the wrong formula. The tutor might compare two loans and ask, ‘Which loan charges interest on the original amount alone?’ You then choose the formula for a new loan and explain why it fits.

Your current work guides the next decision. If the cause of a mistake is unclear, the tutor asks how you got your answer before changing methods.

The dotted arrow shows how earlier results can guide a later lesson. The tutor can use only the work it can see.

## Check your progress

Ask ‘What can I do on my own?’ Suppose the tutor chose the interest formula for you. Your progress summary might look like this.

| Skill | What you showed |
| --- | --- |
| Choose the formula | **Not checked.** I chose compound interest for you. |
| Calculate the balance | **Independently.** You applied 10% twice to £100 and got £121 without help. |
| Explain the difference | **With help.** After a hint, you explained why the second year earns £11 in compound interest and £10 in simple interest. |

Next, try choosing the formula for a new example without a hint. To continue in a new chat, ask for a progress note and paste it there.

## Evidence and limitations

The [evidence review](EVIDENCE.md) explains which teaching methods have research support. Whether this tutor improves learning by switching between them still needs testing.

See [CONTRIBUTING.md](CONTRIBUTING.md) for examples you can use to check the tutor’s behaviour.

Inspired by [Jane Street’s Socratic Tutor](https://github.com/janestreet/agent_skills/tree/45a7e47ad18b692e0df94df5619bc38b482f3d51/socratic-tutor).
