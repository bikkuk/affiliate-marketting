---
title: "The numbers were right. The sentence under them was backwards."
date: 2026-11-29
project: AI Server
status: tested
stack: Nod 0.10.3, llama.cpp, Qwen3.8-27B (community modified) Q5_K_M
hardware: 2x RTX 3060 12 GB, own server
---

I gave n8n's new agent, Nod, a job with an answer key. Use only European Central Bank pages. Find the latest euro rates for four currencies, compare them with the day before, convert 1,250 euros, find the ECB's deposit rate, and end with a German summary in three sentences.

It took 14 minutes on the model on my own server. Every final figure was right: the rates, the rounded percentages, the conversions, the interest rate and its dates. One of the four currencies was a trap. The ECB doesn't publish a rate for the Bangladeshi taka, and the answer said so instead of inventing one.

Then came the summary. It said the dollar and the pound had weakened and the rupee had gained.

The table above it says the opposite. The rates are dollars, pounds and rupees per euro. When the dollar's number goes down, a euro buys fewer dollars, so the dollar got stronger. **All three directions were reversed, under a table of correct numbers, in an answer that opened with "All verified".**

The answer key was written before the run. It checked the numbers and their plus and minus signs, and those were right in the table. It said nothing about the wording of the summary. The mistake only showed up by reading the sentence and asking what it meant. (Two worked values were also off in the fourth decimal. The rounded results were right.)

Getting a test worth trusting took a few tries. The first question went to ChatGPT and then to the local model in the same conversation, so the local model could see the first answer. The second was ambiguous. The third ran without clearing the chat, and the fourth repeated it to an agent that can search its own history. All of those runs got their facts right, but only the second showed that a page had really been read, because that release was only hours old. A new topic, with the answers looked up first, showed the most.

Speed is the other half. The four page lookups took between 1 minute 40 and 10 and a half minutes, the bank job 14. In the first lookup about 15,000 tokens went in before anything happened. Two 3060s read that in 21 seconds and then wrote at about 15 tokens a second. For a lookup you could do yourself, that's slow. For a job that runs while you do something else it might be fine, if you check what it says.

I haven't tested forms, bookings, email, schedules, or another model on the bank job. This is one model on one machine, a community modified Qwen, so it says nothing about Nod on other models. I have no connection to n8n.

The prompts, the full answers including the wrong one, the answer key and the timings are in the [test log on GitHub](https://github.com/Nipoon-Kalam/nod-local-llm-test).
