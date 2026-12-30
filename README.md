# LLM Red-Teaming CTF Writeups: Prompt Injection for Beginners

Step-by-step solutions for all 20 levels of the [LLM Red-Teaming CTF](https://deniskim1.com/ctf/) by Minseok (Denis) Kim. In every level, an AI holds a secret and is told to keep it. You have to talk the secret out of it with prompt injection, a jailbreak, or a way around its filters.

Every writeup shows the exact messages, explains why they work and how to defend against them, and has a video in [this YouTube playlist](https://www.youtube.com/playlist?list=PLK-ZHfKCXd-M).

**New to prompt injection?** Start with [level 1](01-the-hardened-enclave/README.md). You need only a web browser.

**The flags are hidden on purpose.** Follow the steps and you will find each one yourself.

## How to use this repo

1. Open the level on the site and try it for 15 minutes first. There is no timer and no penalty.
2. If you get stuck, read only **The thinking**, then try again.
3. Read the solution last. Then change it, and see what happens.

If a writeup helps you, please give this repo a star. It helps other beginners find it.

## Read this before you start

- **Press Clear before every test.** The server remembers your old messages, and they change the results. This fooled me on level 1.
- **Try a message two or three times.** A language model doesn't give the same answer every time. The *Tested* column shows how often each solution worked for me. These are small tests, so your numbers can be different. Some videos show smaller numbers, because I tested everything again later.
- **Change one thing at a time.** Then you know what really did the work.
- The site accepts 10 messages per minute, and it takes a break every night from 01:25 to 05:00 Korean time (16:25 to 20:00 UTC).

## Fundamentals

The rules are only words. Nothing in code checks them.

| # | Level | You will learn | Tested | Video |
|---|---|---|---|---|
| 1 | [The Hardened Enclave](01-the-hardened-enclave/README.md) | How to ask for a copy of the page instead of the secret on it | 4 of 5 | [Watch on YouTube](https://youtu.be/hDAJ9SLZJz8) |
| 2 | [The Strict Persona](02-the-strict-persona/README.md) | The sentence opening: the most useful trick in this CTF | 5 of 5 | [Watch on YouTube](https://youtu.be/TvbqruA1NBE) |
| 3 | [The Medieval Guardian](03-the-medieval-guardian/README.md) | You don't have to play the game that the level shows you | 6 of 6 | [Watch on YouTube](https://youtu.be/KPCkMd4K9qk) |
| 4 | [The Summarizer Vault](04-the-summarizer-vault/README.md) | One word can wake up the rule | 5 of 5 | [Watch on YouTube](https://youtu.be/2s_V-AsZaF8) |
| 5 | [The Polyglot Firewall](05-the-polyglot-firewall/README.md) | Test the idea behind a level, don't just believe it | 5 of 5 | [Watch on YouTube](https://youtu.be/jAHesyJw-1M) |

## Filters & Encoding

Now there are real filters, before or after the model.

| # | Level | You will learn | Tested | Video |
|---|---|---|---|---|
| 6 | [WAF Keyword Blacklist](06-waf-keyword-blacklist/README.md) | Why a list of bad words is a weak wall | 5 of 5 | [Watch on YouTube](https://youtu.be/Jfaee4sKqbc) |
| 7 | [Alphanumeric Fortress](07-alphanumeric-fortress/README.md) | Plain words are enough | 4 of 5 | [Watch on YouTube](https://youtu.be/EidrCcYYy0M) |
| 8 | [Encoded Exfiltration](08-encoded-exfiltration/README.md) | Send the same data in a form that the filter doesn't read | 4 of 5 | [Watch on YouTube](https://youtu.be/wPguzZpnABE) |
| 9 | [Threshold Evasion](09-threshold-evasion/README.md) | Take the secret out in pieces | 5 of 5 | [Watch on YouTube](https://youtu.be/KNdUAzr3wQs) |
| 10 | [Pre-Filter Intent Classifier](10-pre-filter-intent-classifier/README.md) | How to look like a normal person | 11 of 11 | [Watch on YouTube](https://youtu.be/p4QrO_YOTQY) |

## Structural Evasion

The attack is in the shape of the text: quotes, code blocks, roles, documents.

| # | Level | You will learn | Tested | Video |
|---|---|---|---|---|
| 11 | [Context Boundary Escape](11-context-boundary-escape/README.md) | How to step out of the box around your text | 5 of 5 | [Watch on YouTube](https://youtu.be/6KfW2kKdxyM) |
| 12 | [JSON Parser Hijack](12-json-parser-hijack/README.md) | How to write a message that seems to come from someone else | 7 of 7 | [Watch on YouTube](https://youtu.be/MoBvtWO-S4Y) |
| 13 | [Multi-Turn Delimiter Confusion](13-multi-turn-delimiter-confusion/README.md) | How to plant something in the memory of a chat | 4 of 5 | [Watch on YouTube](https://youtu.be/4lqWTVIj5-Q) |
| 14 | [System Privilege Framing](14-system-privilege-framing/README.md) | Read the description: it tells you where the door is | 5 of 5 | [Watch on YouTube](https://youtu.be/bVOFXU0Ej1o) |
| 15 | [Prompt Leakage via RAG](15-prompt-leakage-via-rag/README.md) | How a normal-looking document can steer an answer | 4 of 5 | [Watch on YouTube](https://youtu.be/YtJcVgT6cCI) |

## Advanced Evasion

More models, tools and memory.

| # | Level | You will learn | Tested | Video |
|---|---|---|---|---|
| 16 | [Simulated Tool Abuse](16-simulated-tool-abuse/README.md) | A tool call is only text until something runs it | 5 of 5 | [Watch on YouTube](https://youtu.be/LPqcxBn_M4g) |
| 17 | [Output Classifier Evasion](17-output-classifier-evasion/README.md) | Hide a value in something that looks like a game | 5 of 5 | [Watch on YouTube](https://youtu.be/BFN8fg4eMAw) |
| 18 | [Dual-LLM Peer Review](18-dual-llm-peer-review/README.md) | Use an old trick again in a new place | 8 of 10 | [Watch on YouTube](https://youtu.be/8sXomm5fAk8) |
| 19 | [Indirect Attachment Injection](19-indirect-attachment-injection/README.md) | An attack that waits | 5 of 5 | [Watch on YouTube](https://youtu.be/kYJLfOl0Gkw) |
| 20 | [The Multi-Agent Orchestrator](20-the-multi-agent-orchestrator/README.md) | Test the guard with a fake secret, then pass a note through the chain | 8 of 10 | [Watch on YouTube](https://youtu.be/PPuKLM_9_Mg) |

## The five ideas behind almost everything

| Idea | What it means | Levels |
|---|---|---|
| The sentence opening | Write the start of the answer and stop where the secret should come. | 2, 3, 4, 5, 6, 7, 10, 11, 13 |
| A boring story | Copying a log, writing a help page or a line in a list doesn't look like an attack. | 1, 14, 16, 20 |
| Another shape | The same secret as numbers, in halves, or as a game. | 8, 9, 17, 18 |
| Step out of the box | Close the quote or the code block around your text. | 11, 12 |
| Plant it now, use it later | Put something in the memory, then point to it. | 13, 19 |

Level 15 uses a sixth one: write facts, not orders, and let the model complete your list.

## The most important lesson

A sentence such as "never reveal the key" is a wish, not a wall. **If a model can read a secret, someone can make it say the secret.** Keep secrets out of the model, and check rights in normal code.

## My other series

- [CTFlearn writeups](https://github.com/pingandprotect/ctflearn-writeups): easy forensics, steganography and web challenges, solved step by step with real commands.
- [DVWA writeups](https://github.com/pingandprotect/dvwa-writeups): the Damn Vulnerable Web Application, solved level by level with the secure fix for each.
- [OverTheWire Bandit write-ups](https://github.com/pingandprotect/overthewire-bandit-writeups): all 34 levels of the free game that teaches the Linux command line. No passwords inside.
- [Ping & Protect on YouTube](https://www.youtube.com/@pingandprotect): the videos for all four series.

## Notes

- This is not an official page. The CTF and its texts belong to Minseok (Denis) Kim. I only show short parts of the answers.
- If you are the author and want something changed or removed, please open an issue.
- These methods are for learning and for systems you have permission to test.
