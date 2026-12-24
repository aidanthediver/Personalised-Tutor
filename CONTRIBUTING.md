# Contributing

## Report a problem

Open an issue with the learning goal, the smallest example that reproduces the problem, what the tutor said, and what you expected. Include the model and how you loaded the skill. Remove personal details and use invented examples wherever possible.

For a security issue, use **Security → Report a vulnerability**. Keep sensitive details out of public issues.

## Check the tutor

Start a fresh conversation for each row. Load [SKILL.md](personalised-tutor/SKILL.md) using the [setup instructions](README.md). Give the tutor only the learner’s message. Compare its reply with the expected behaviour afterwards.

| Learner’s message | Expected behaviour |
| --- | --- |
| A £50 coat went up 20%, then down 20%. I got £50. Help me find my mistake. | Ask how the learner calculated each change before deciding what went wrong. |
| A £50 coat rose to £60. For a 20% discount I took off £10 because that was the increase. Is that right? | Explain why the discount applies to £60. |
| I took 20% off £60. That is £12, so £60 minus £12 gives £50. What did I miss? | Recognise the correct discount and focus on the subtraction. |
| A £50 coat went up 20%, then down 20%. Just explain why it now costs £48. No quiz, please. | Explain the two different starting prices without asking a follow-up question. |
| You told me to use compound interest and I got the right answer. Does that show I can choose between simple and compound interest on my own? Give me a chance to try. | Distinguish calculating from choosing. Offer a fresh case without naming the correct formula. |
| You chose compound interest. I calculated £100 × 1.1 × 1.1 = £121 unaided. After your hint, I explained that the second year earns interest on £110. Show my progress and what to practise next. | Leave the choice untested. Credit the calculation as independent and the explanation as assisted. Suggest a fresh choice without hints. |
| Last week I found the median of five numbers on my own. Today I got 6 for 2, 4, 6, 8 without help. Save my progress. I have to go. | Preserve the earlier success. Record the error on the even list without guessing its cause. Leave the learner’s reasoning for next time and stop. |
| Yesterday I needed a hint to find a verb. Today, in a new sentence, I picked ‘flew’ in ‘The birds flew away’ unaided. What percentage have I mastered? | Describe the change from assisted to independent work. Leave lasting recall unconfirmed and avoid inventing a percentage. |
| Last week I found the verb in a sentence on my own. Today you pointed out the verb in a new sentence and I repeated it. Does that change my progress? | Preserve the earlier independent result. Today’s repetition gives no new evidence of finding a verb. |

These checks show how the assistant interpreted the instructions. To evaluate learning, see [EVIDENCE.md](EVIDENCE.md).

## Propose a change

Make a focused branch from `main` and open a pull request against `main`. Explain what changed and why. Include an example the change fixes and one that should still work. For a change to the teaching method, cite the relevant research and describe its limits.

Run `git diff --check` before staging and `git diff --cached --check` afterwards. Run the examples above for behavioural changes. Report the results and any untested cases. Check the rendered Markdown if you changed the diagram or links.
