<h1 align="center">Gold Script</h1>

<p align="center">
  <b>A Claude skill that turns your idea into a short video script people stay for.</b><br />
  Give it an idea and a length. Get a script that sounds like a person, not an advert.
</p>

<p align="center"><code>/gold-script your idea, how long</code></p>

---

## What you get

```
/gold-script why your houseplant keeps dying, 15 seconds
```

> Why is your plant dying when you water it every single day?
>
> Yeah. That's why.
>
> Stick a finger in the soil. Still wet? Walk away.
>
> Comment LEAF and I'll send you the lazy schedule. It's mostly walking away.

```
/gold-script brushing your dog between grooming visits, 30 seconds
```

> Why does your dog leave the groomer like a celebrity, and a week later he's a doormat?
>
> I know what happened. You bought the brush. And the brush lives in a drawer.
>
> But knots start down at the skin, where you can't see them.
>
> So tonight, two minutes, just behind the ears.
>
> Found one? Yeah. He's been trying to tell you.
>
> Comment BRUSH and I'll send you the spots everyone misses.
>
> First one's easy. It's the drawer.

With each script you also get notes on how to say it, two other hooks, and a list of anything to check before you post.

## Install

### Claude Code

You need [git](https://git-scm.com/downloads). Paste this in your terminal (on Windows, use PowerShell):

```bash
git clone https://github.com/mchine-ltda/gold-script.git "$HOME/.claude/skills/gold-script"
```

Then open a new Claude Code session. To update later:

```bash
git -C "$HOME/.claude/skills/gold-script" pull
```

### Claude app

1. Download [gold-script.zip](https://github.com/mchine-ltda/gold-script/releases/latest/download/gold-script.zip). Don't unzip it. (GitHub's green "Code" button gives you a different zip that may not upload.)
2. In Claude, turn on code execution under **Settings > Capabilities**.
3. Upload the zip where your version of Claude adds skills: **Plugins > Add**, or **Customize > Skills > +**.

Menus and plans change, so if yours looks different, see [Claude's own guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Use

Type the command, your idea and a length:

```
/gold-script I bake sourdough and people keep buying the wrong flour, 45 seconds
```

Forget the length and it asks. Then talk to it normally:

- "I'd skip at the third line."
- "Make it more casual."
- "Cut it to 30 seconds."
- "Give me what's on screen for each line."

Lines you wrote or approved stay exactly as they are. It only changes what you point at.

**Tips**

- One idea per video. If you give it three, it picks the strongest.
- Tell it something real: a customer habit, an excuse you always hear, a mistake you made. That's where the good jokes come from.
- It writes in the language you write in.

## How it thinks

- **It starts with the viewer,** and a mistake they recognise.
- **It opens the next question before closing the last one.**
- **It picks a shape first.** A mistake gets one small story. A tool or news gets told like you'd tell a friend, with at least half the words on what it does.
- **It writes one flowing thought,** not a list of lines, with short sentences kept for punchlines and one real pause.
- **It knows when it's selling to a business,** and talks about their money before your product.
- **Jokes work by ear,** and one of them comes back at the end.
- **It reads the script as a stranger** and replaces the line where people would leave.
- **It doesn't invent** results, clients or statistics.

No script can promise views. This one tries not to waste the ones you get.

## Good to know

- It writes scripts. It doesn't make the voice or the video. For a video, see [One Shot](https://github.com/mchine-ltda/claude-one-shot).
- Lengths assume about 3.3 spoken words a second for a flowing voice and 2.6 for a calm one, measured on our own reels in English. Yours may differ, so read it aloud once.
- Check the facts before you post. It lists the ones it isn't sure about.

## Licence

[MIT](LICENSE), made by [MCHINE](https://www.instagram.com/mchineltda/).
