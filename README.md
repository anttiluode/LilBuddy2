# LilBuddy2

Edit: https://github.com/anttiluode/LilBuddy3 alrady exists also. It has fatigue and gating. 

![pic](lil.png)

A small AI that keeps thinking between messages, and that you can watch think. This is the easy-to-run version of
[LilBuddy](https://github.com/anttiluode/LilBuddy): one repo, three packages, no lens to compute.

It is a frozen Qwen3-1.7B (nothing is trained) with a private notebook it writes in when nobody is talking to it, a
**frame of mind** that persists, a **silent look-ahead** before each thought, and a **push** that brings it back to its
thread when it sees itself about to drift. The page shows all of it, including a readout of what it is thinking about
that can disagree with what it says. It can also choose, by itself, to tell or ask you something. It remembers its
life across restarts.

## Run it

```
pip install -r requirements.txt
python lilbuddy.py --user (Your name) 
```

The page opens at http://127.0.0.1:7860. The first run downloads Qwen3-1.7B (about 3.4 GB) and LilBuddy's pack
(130 MB) from Hugging Face; after that it starts in seconds.

- **GPU** (any CUDA card with about 6 GB free): it thinks a thought every few seconds.
- **CPU only**: it works, but slowly (light mode: shorter thoughts; roughly a thought a minute, a reply in about a
  minute).
- `python lilbuddy.py --steps 6` prints six thoughts in the terminal instead of opening the page.
- `--fresh` starts a new life (the old one is kept in `state_old_<time>`).
- `--user Antti` tells it who is talking. By default it does not know, and its notes say `Someone said: ...`.
- `--public --host 0.0.0.0` runs a shared LilBuddy (everyone talks to the same one; controls closed; one message per
  visitor every 20 seconds).
- `python tests/test_buddy.py` runs the plumbing checks on a tiny random model (no download, under a minute).

### The pack

LilBuddy reads its own mind through a lens: the J-lens word directions at one layer of Qwen3-1.7B, a baseline, and a
rotation into the layer where it pushes. Computing those takes the full
[OffsetResolvedJspaceLens](https://github.com/anttiluode/OffsetResolvedJspaceLens) and
[SelfSteeringAI](https://github.com/anttiluode/SelfSteeringAI) runs (gigabytes). The pack is just the part LilBuddy
uses, in one file, at [huggingface.co/Aluode/LilBuddyLenses](https://huggingface.co/Aluode/LilBuddyLenses). It is
downloaded automatically. To use a local copy: `python lilbuddy.py --pack Qwen3-1.7B.pack.pt`.

## What you see

- **Current frame**: the gist of the thread it is on, shown as the J-lens words that stand out in it. Under it, three
  bars:
  - **foreseen**: how much of the frame is in the next moments it imagined (1 = as present as when the thread began);
  - **last thought**: how much of the frame is in what it actually wrote;
  - **push**: how hard it is steering back.
- **Active concepts**: the J-lens words most unusually present in the thought it just wrote.
- **Private thoughts**: its notebook, thought by thought, streaming as it writes.
  - Text written under a push is shaded.
  - Under each thought, in grey, is the future it imagined and threw away.
  - Thread changes and wandering are marked.
- **Conversation**: **Ask** interrupts its thinking and gets a reply. **Tell (no reply)** puts something into its
  notebook for it to think about.
- **Threads**: what it has been thinking about. A thread can be active, unfinished (put aside), exhausted (it looped
  or ran dry), or returned to (↺).
- **Controls**:
  - **think**: pause or resume its private thinking (it still answers when asked).
  - **foresight**: the silent look-ahead before each thought. Off = it never looks ahead, so it never steers.
  - **push** (0–1): the strongest pull back toward its frame, used only when the foreseen future drifts below the tick
    (0.6). 0 = it never steers and drifts freely; higher = it holds its thread harder, and above ~0.8 the writing can
    get stiff or strange. It does not change how often it thinks.
  - **pace**: seconds of rest between thoughts. It only sets how fast it thinks and how hard the GPU works; it does not
    change what it thinks.
  - **imagined futures**: show or hide the discarded look-aheads.

## How it works

One thought (about 40 tokens) at a time, while nobody is talking to it (`buddy/mind.py`):

1. **Frame.** The gist of the current thread: the mean layer-15 state of the text that started it, minus a baseline.
   It drifts slowly toward what it writes.
2. **Foresight.** Before writing, it silently imagines the next 24 tokens, measures how much of the frame is still in
   them, and throws them away.
3. **Push.** If the imagined future has drifted below 0.6 of the frame, it pushes the frame into the network while it
   writes: rotated from layer 15 into the "later" channel at layer 9, stronger the further it drifted. If the future
   fits, it does not push at all.
4. **Notebook.** It writes the thought into its notebook, a plain document of dated entries. It may not copy any
   6-token run of its own notebook (it used to loop on its own paragraphs).
5. **Choice.** It asks itself, in a note that is never written down, whether to keep thinking, tell, or ask. If tell
   or ask wins clearly, and is above its usual lean, it writes a short message in the chat.
6. **Threads.** A thread ends when it loops, runs dry, or after ten thoughts. Then it wanders for two thoughts with no
   push, and a new thread starts from where the wandering went; every third time it returns to an unfinished one.
   These rules are hand-written: the unsolved part.

When you talk to it, the exchange goes into its notebook as a real event, marked `⟦heard⟧` (or `⟦shown⟧`, `⟦said⟧`,
`⟦asked⟧` for its own messages), and becomes a new thread. The model is never allowed to write that mark, so it can
imagine conversations (it does) but cannot forge one; imagined ones are tagged on the page.

For a conversation the page also shows the message read alone (**heard**) and its reply read alone (**said**). Once,
its reply was politely sceptical ("I can't verify that") while **said** read "bogus, alleges": the readout and the
words disagreed. That gap is the most interesting thing it has shown so far, and it is one example.

## Limits

- We make no claim that it is conscious or that it feels anything. It does not learn: the weights are frozen, and its
  memory is the notebook and the stored frames.
- It is a 1.7B model: it confuses dates, misreads who it is talking to and makes things up.
- The J-lens labels are noisy (code words, pieces of other languages). Read them as a weather report, not word by word.
- The meters track what the text is about, not whether it is any good.

What was learned building it, mistake by mistake (copying, endless goodbyes, imagined interviews, forged memories, a
tech-support first morning, the "I am a machine" countdown), is written up in the
[LilBuddy README](https://github.com/anttiluode/LilBuddy).

## Credits

Idea and direction: Antti Luode (PerceptionLab). Design critiques: Sol (ChatGPT) and Neon (Gemini). Built by Claude
(Opus 5.5). Builds on SelfSteeringAI, OffsetResolvedJspaceLens and InnerSpeech2 (github.com/anttiluode).

Do not hype. Do not lie. Just show.
