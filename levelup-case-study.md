# LevelUP — An AI English Tutor Built Around Voice Practice

LevelUP helps learners turn spoken English mistakes into targeted practice. A learner talks through a topic by voice, reviews feedback on their own wording and then rewrites material drawn from that conversation. The tutor uses previous exercises and recurring mistakes to plan the next session. [LevelUP product](https://towardslevelup.ru/)

## From Live Audio to the Next Exercise

1. **Conversation.** A browser client streams audio through a Node.js WebSocket relay to Gemini Live. The conversation follows a small set of discussion goals and adapts to the learner's CEFR level. The relay supports session resumption and records time to first audio and disconnects to help diagnose the live experience.
2. **Feedback.** After a conversation, structured LLM outputs identify issues in grammar, word choice and naturalness. The feedback highlights the original wording, explains the issue and supplies a suggested rewrite. This gives learners a concrete example to review.
3. **Practice and planning.** Exercise generation reuses material from the learner's conversation. The learner rewrites the sentence or idea in their own words. Recent practice, recurring difficulties and learner goals inform the tutor's next recommendation. [Product walkthrough](https://towardslevelup.ru/)

The web application uses React, with Python and FastAPI for application logic and PostgreSQL for persistence. The WebSocket relay handles the latency-sensitive audio path. Feedback generation and daily lesson planning use structured model responses, which allows the interface to render corrections and exercises consistently.

## Evaluation and Production Decisions

I compared four model and reasoning configurations on a sample of production inputs. I checked the quality of grammar feedback, fidelity to the learner's quoted words and p50 and p90 latency. Quote fidelity matters because corrections are anchored to wording the learner actually used.

I also used Langfuse traces to evaluate prompt caching and model routing. For extracting facts from learner history, I compared configurations by cost per successful extraction so that differences in response validity were reflected in the comparison. For live audio, I tracked time to first audio and disconnects separately from post-call model latency.

## My Role

As founder and product engineer, I took LevelUP from prototype to paid launch. I built the voice relay, conversation and feedback flows, and evaluation instrumentation. I used learner interviews and onboarding data to prioritize changes and led a three-person team through implementation and release. [Try LevelUP](https://towardslevelup.ru/)
