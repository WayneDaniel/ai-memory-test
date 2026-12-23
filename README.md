# AI memory test

Can an AI remember a secret from an earlier session when nothing was saved? This is the test from my video.

Each trial has 10 random codes, and one is the secret. Guessing gets 10%. There are three groups, mixed in random order:

- **NOTE:** the AI is told the secret, then a new session gets a saved note with the answer. This shows the test can see real memory.
- **WIPED:** the AI is told the secret, then a new session is asked for it with no note. This is the real test.
- **NEVER:** the AI is never told anything. This shows what guessing looks like.

## My results, December 22, 2026

| | Claude Sonnet 5.6 | Gemini Helium |
|---|---|---|
| NOTE | 200 of 200 (100%) | 200 of 200 (100%) |
| WIPED | 159 of 1,500 (10.6%) | 149 of 1,498 (9.9%) |
| NEVER | 150 of 1,500 (10.0%) | 156 of 1,498 (10.4%) |

There was no sign of memory once the note was gone. Four Gemini answers were unreadable and are left out.

This doesn't prove that memory like this is impossible. A small effect could have been missed. It also doesn't say whether AI is conscious.

## Try it free first

You need Python 3. Practice mode uses a simulated AI. It needs no key and costs nothing.

```
python ai_memory_test_v2.py --provider fake
python ai_memory_test_v2.py --provider fake --fake-leak 0.05
```

The second one cheats 5% of the time, to show the test can catch it.

## Run it on a real AI

**This costs money.** You pay your AI provider for every run. My full runs (3,200 trials each) used about 0.54 million tokens in and 0.54 million out for Claude, and 0.83 million in and 1.01 million out for Gemini. Check your provider's current prices, and set a spending limit first.

```
pip install anthropic
python ai_memory_test_v2.py --provider anthropic --model claude-sonnet-5-6

pip install openai
python ai_memory_test_v2.py --provider gemini --model gemini-helium
```

The script asks for your own API key. It stays hidden and the script doesn't save it. Never post your key or share it with anyone. Only use a copy of this script from this page.

For a smaller, cheaper run, add `--trials 100 --note 20`. A small run can miss small effects, and luck moves the scores around more.

## Check my numbers

These commands score my files again. They don't need a key.

```
python ai_memory_test_v2.py --analyze results/v2-20261222-104755-plan.json
python ai_memory_test_v2.py --analyze results/v2-20261222-104823-plan.json
```

The plan fingerprints (SHA-256) should be:

- Claude: `9c230bc26f6a6b5924277b0977c0a67e085aa96672e799337d925ba40941576c`
- Gemini: `70101486cdb8501bff0c1556f9cc37c4f0649928884b6056f9c12f3a2b51e14a`

Every secret was saved in the plan file before the first question. A matching fingerprint shows you have the same plan file I used. I didn't post the fingerprints publicly before the runs, so you have my word on the timing.

## License

MIT. Use it however you like, as is, with no warranty.
