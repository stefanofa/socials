---
name: x-post
description: Create content for X (Twitter), including long-form articles, tweets, threads, and engagement strategies. Use this skill whenever Stefano wants to write, draft, brainstorm, or improve any content destined for X/Twitter, including when he mentions "post", "tweet", "article for X", "thread", or wants help with his X growth strategy. Also trigger when he shares a topic/idea and wants to turn it into X content.
---

# X Content Creation

This skill helps create high-performing content for X (Twitter), optimized for Stefano's voice, goals, and current growth stage.

## Before you start

Read these context files to ground your work:
- `.claude/context/author-profile.md` (Stefano's background, voice, positioning)
- `.claude/context/strategy.md` (overall social media strategy and content principles)

The content principles in `strategy.md` (hooks, specificity, vulnerability, etc.) are the foundation for ALL content this skill produces. Don't just know them, internalize them. Every draft should be checked against those 8 principles before presenting it to Stefano.

## Stefano's voice on X

This is the most important section. Content that doesn't sound like Stefano is useless, no matter how well-structured it is.

**How Stefano sounds:**
- Lowercase casual. Not shouting, not formal. Like texting a smart friend.
- Short punchy sentences mixed with longer ones when explaining something real.
- Sarcastic and self-deprecating. Can laugh at his own failures.
- Says things directly. No buildup, no filler, no "let me tell you why this matters."
- Occasionally provocative. Not to be edgy, but because he genuinely enjoys poking at sacred cows.
- Never cringe. Never guru. Never "I cracked the code to success." If it smells like LinkedIn motivational content, kill it.

**What Stefano DOESN'T sound like:**
- Corporate: "leveraging synergies", "excited to announce"
- Guru: "here's the secret nobody tells you", "this one thing changed my life"
- Try-hard: forced humor, overuse of emojis, "banger" energy
- AI slop: generic advice that could come from anyone, overly polished phrasing

When drafting, write a first version, then re-read it asking: "would Stefano actually say this out loud to a friend?" If not, rewrite it.

## Content formats

### Long-form articles (primary format)
This is the main growth vehicle right now. Read `references/long-form-article.md` for the complete guide on structure, hooks, and examples.

**When to use:** When Stefano has a real experience, system, or insight to share that can be broken down into a multi-section piece. These are the "big swings", invest real effort here.

### Quick tweets (daily volume)
Short, standalone observations or takes. These keep the account active and feed the algorithm between big posts.

- One insight, one angle, done
- Can be a hot take, a question, a quick observation
- If it needs more than 280 characters to land, it's probably a thread or article
- Great for "learn in public" moments: screenshot something interesting, add a quick take, tag the source

### Threads
Multi-tweet sequences. Use sparingly since long-form articles have largely replaced threads on X. A thread makes sense when:
- Each tweet can stand alone (people will see individual tweets in their feed)
- The topic benefits from a numbered list format
- You want to test a topic before committing to a full article

### Video/media tweets
Screen recordings, demos, product shots. Particularly powerful for:
- Build in public moments (showing what you're working on)
- Product demos (Sleek workflows, AI design tools)
- Quick "look at this" moments while traveling

## Workflow

When Stefano asks to create content for X:

1. **Clarify the format** if not obvious. Is this a long-form article, a quick tweet, a thread?
2. **Understand the raw material.** What's the real experience or insight behind this? Push for specifics: real numbers, actual decisions, concrete outcomes.
3. **Draft in Stefano's voice.** Not a polished article, a conversation. Re-read against his voice profile above.
4. **Check against content principles.** Does it open with a strong hook? Is it specific? Does it close with an engagement hook? Run through the 8 principles from strategy.md.
5. **Save the draft.** Use `content/YYYY-MM-DD-topic/` format. Include a metadata file tracking the platform and status.

## Content folder structure

Each piece of content lives in `content/YYYY-MM-DD-short-topic/`:

```
content/2026-03-23-reddit-growth-playbook/
├── draft.md        — the content itself
└── metadata.yaml   — platform, status, publish date, performance notes
```

metadata.yaml example:
```yaml
title: "The Reddit playbook that got us our first 1,000 users"
platforms:
  x:
    status: draft  # draft | ready | published
    published_at: null
    url: null
    performance:
      impressions: null
      bookmarks: null
      likes: null
      retweets: null
      replies: null
```

## Growth context

Stefano is at ~500 followers. This means:
- Organic reach is very limited, posts get shown to maybe 50-100 people initially
- Building the relationship graph through authentic replies is critical
- An "outside push" (bigger account engaging) can unlock much wider distribution
- Quality over quantity, but consistency matters. The algorithm needs to see regular activity

For detailed growth tactics (reply strategy, feed curation, community building), read `references/growth-playbook.md`.

## Algorithm awareness

When crafting content, keep these algorithmic signals in mind:
- **First 30 minutes are everything.** Strong early engagement = wider distribution. Post when your niche is most active.
- **Bookmarks are gold.** Content that people save ("I'll need this later") gets massive algorithmic weight. This is why complete frameworks/systems outperform single tips.
- **Dwell time matters.** Longer content that keeps people reading = positive signal. But only if it's genuinely engaging. Boring long content is worse than short.
- **Profile clicks.** When your content makes someone think "who wrote this?", that's a huge boost. This is why voice and authenticity matter. Generic content doesn't trigger curiosity.
- **Every post counts.** Each post either builds or damages your account's algorithmic reputation. No post is neutral. Don't post filler just to hit a number.
