# Digital Environment — Browser, Desktop, Extensions

> Configure your laptop to be a productivity fortress, not a distraction machine.

---

## Browser Extensions (Install Today)

```
CHROME/FIREFOX EXTENSIONS:
━━━━━━━━━━━━━━━━━━━━━━━━

☐ "Unhook" — Removes YouTube: Home feed, Sidebar, End cards, Comments
   → YouTube becomes a SEARCH TOOL, not a rabbit hole

☐ "LeechBlock NG" — Time-based website blocker  
   → Block social media during 8 AM - 6 PM
   → Can set it to be unoverridable

☐ "News Feed Eradicator" — Replaces social media feeds with a quote
   → If you MUST check FB/LinkedIn, you see no feed

☐ "Distraction Free YouTube" — Removes Shorts, suggestions, trending
   → Combined with Unhook = YouTube is just a search engine

☐ "Forest" (Chrome extension) — Plant virtual trees during study
   → Gamifies focus time

☐ "StayFocusd" — Nuclear option: blocks ALL listed sites after daily limit
```

---

## Desktop Setup

```
DURING STUDY HOURS:
☐ Only study-related tabs open in browser
☐ Close email (check 2x/day: morning and evening)
☐ Close Slack/Discord/communication apps
☐ Full-screen your code editor (no visible distractions)
☐ Use multiple desktops: Desktop 1 = Study, Desktop 2 = Communication
   → Stay on Desktop 1 during study blocks

TERMINAL SHORTCUT:
Add this alias to your .bashrc/.zshrc for quick site blocking:

  alias block='sudo sed -i "s/^#\(.*DOPAMINE BLOCK\)/\1/" /etc/hosts'
  alias unblock='sudo sed -i "s/^\([^#].*DOPAMINE BLOCK\)/#\1/" /etc/hosts'

Now you can type 'block' and 'unblock' to toggle website blocks.
```

---

## Bookmark Organization

```
Bookmark Bar (visible):
  📚 LeetCode | 📘 Neetcode | 📗 System Design Notes | 🤖 AI Plan
  → Only productive bookmarks visible

Hidden folder (in bookmark manager):
  Everything else

The visual cue of seeing productive bookmarks = reminder of priorities
```

---

**Next**: [05 — Social Environment](./05-social-environment.md)
