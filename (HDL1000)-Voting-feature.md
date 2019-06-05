---
Draft started: 2019-05-29
Status: active
---

## What changes and why?

We would like to have a usable voting implementation in Haro. In the last few months, we reached the conclusion that the majority of the voting bots on Telegram are fairly unstable nowadays. Also, it would be better to have control over the data and to be able to customize the flow to our needs. In our case, we do weekly RSVP votings, where a templating functionality would be a huge improvement.

- Must have: public voting (display who voted what)
- Nice to have: vote templates

## Implementation notes

The control flow should have a very similar implementation as https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/conversationbot.py.

## States

1. Get title (non-skippable)
2. Get description (or skip)
3. Get answers (or done when ready)
4. Set mode: single- or multi-select

## Implementation

See https://github.com/vacianimeklub/haro/pull/2.

## Learnings

- Dispatcher priority matters. The conversation handler for this feature should have higher priority than the stats handler, as otherwise the stats handler will eat up all the updates before the conversation handler could process it.