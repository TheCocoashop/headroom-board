# Headroom

*load less.*

**English** · [Deutsch](README.de.md)

A calm, shared board for home and family, in a single HTML file, with a braindump box for when your head is full.

> The user interface is currently in **German**. If there are English-speaking users, I can translate it. Just open an issue and let me know.

**[▶ Try the live demo](https://thecocoashop.github.io/headroom-board/)** · no account, nothing to install, your entries stay in your own browser.

<p>
  <img src="screenshots/overview.png" width="260" alt="Braindump and overview">
  <img src="screenshots/capture.png" width="260" alt="Quick capture of a thought">
  <img src="screenshots/categories.png" width="260" alt="Tasks by category">
</p>

## Put it on your phone

You don't need GitHub and you don't need to download anything.

**iPhone / iPad**
1. Open https://thecocoashop.github.io/headroom-board/ in **Safari** (not in the browser inside Instagram or other apps).
2. Tap **Share** (square with an arrow). On newer iPhones, first tap the menu button next to the address bar, then **Share**.
3. Tap **View More** if needed, choose **Add to Home Screen**, then **Add**. Leave **Open as Web App** switched on.

**Android**
1. Open the link in **Chrome**.
2. Tap **⋮** in the top right.
3. Choose **Add to Home screen** (or **Install app**).

Then open Headroom from the new icon and **only then** enter your own tasks: on iPhone the icon has its own storage, separate from Safari. Delete the example tasks whenever you like.

Your data stays on this device only. If you clear website data, it is gone. You need an internet connection to open the app.

## Why I built this

I am neurodivergent myself. It's not only the big projects that stay undone for me, it's above all the tiny ones: things that sometimes take just **one minute**, still don't get done, and keep adding to my **mental load** the whole time.

Typical project tools expect you to maintain them regularly, click through layers and still remember where you were after a break. I wanted something with a very low threshold: everything on one page, easy to get back into, and visible to everyone at home, so that one head doesn't have to carry it all.

## What helps me most

**One-minute tasks belong on the board too.** Nothing is too small. What's on the board, I no longer have to keep in my head.

**The braindump** (called *Denkarium* in the app, a "thought basin", think Pensieve). When there's too much in my head again, every little thing goes in, without sorting it. A few minutes later I'm fully regulated, just from writing it down. I can sort it out later.

**Routines and habits** I don't use much yet. I still think they matter, as a way to observe and understand myself better.

This is my experience. Yours may be different.

## Who it might help

Mainly people with **ADHD** or **AuDHD** (autism and ADHD), and the people who live with them.

| In everyday life | In Headroom |
|---|---|
| A thought shows up and is gone again | **Braindump:** capture now, sort later |
| A big task is impossible to start | **Subtasks** and an **effort** rating (e.g. under 30 minutes) |
| Out of sight, out of mind | **Overview** of everything open and in progress |
| Recurring things have to be remembered again and again | **Routines** and **habits** |
| "Who was going to do that?" | **Assignment** to one person or both |

This is not a therapy or medical product and does not replace professional advice. It is a tool that grew out of practice and has not been scientifically tested. What helps one person may bother another.

**Good to know:** Headroom shows due dates and "overdue", counts habit streaks and has an "urgent" flag. That motivates some people and puts pressure on others, especially with a strong need for autonomy (PDA profile). Due dates and urgency are optional and can simply be left empty.

## What's inside

Kanban overview, categories, due dates and calendar, routines, habits, wishlist, and the braindump (Denkarium) with export to Apple Reminders. The template uses neutral names ("Person 1" and "Person 2") and comes with two example tasks per category that you can delete. Names and categories can be changed in the app, see below.

## Make it yours

The example categories and "Person 1 / Person 2" are only a starting point. Not everyone has a garden or a bedroom to furnish, and that's fine.

Tap **⚙ Anpassen** (at the bottom of the page, or in the friendly note at the top) to:
- **Tick the categories that fit your life** and untick the rest. Unticked ones are hidden. Your own tasks in them are kept; untouched example tasks are removed.
- **Rename categories or change their icon**, or **add your own** (for example "Pets" or "Studies").
- **Enter your own names**, or choose **"Nur ich"** (just me). Then everything about assignment, filters and "who owns this device" disappears.
- **Braindump per person** ("Jede Person für sich"): each device only shows the thoughts of the person it belongs to. This is a view, not protection: with sync, all thoughts are stored in the same database.

Nothing is forced. You can ignore the note, close it with ✕, or leave everything as it is. With sync switched on, names and categories are shared between your devices.

## Why "Headroom"?

Headroom is the clearance height on a sign under a bridge: how much room is left between the road and the ceiling. That's what this is for. Less in your head, more room above it.

## Run it yourself

1. On a computer, download `hausboard.html` and open it in your browser, or serve the repository folder as static files (nginx, Caddy, Web Station …).
2. Delete the example tasks and add your own.

Without further setup, your data stays in that browser's `localStorage`.

### Sync between devices (optional)

Sync uses Firebase Firestore. You enter the configuration in the browser; it is not part of the code.

**Important:** Secure your Firestore rules yourself, otherwise anyone with the configuration can read and change your data. Family tasks can be very personal.

Collections used: `hausboard`, `hausboard_wishlist`, `hausboard_routinen`, `hausboard_gewohnheiten`, `hausboard_denkarium`.

Fonts (Google Fonts) and Firebase are loaded from external servers.

### Braindump and Apple Shortcuts

- `?denk` opens quick capture directly, `?denk=Text` saves immediately.
- Export to Reminders uses an Apple Shortcut named **"Hausboard Erinnerungen"**: Shortcut Input (Text) → Split Text (New Lines) → Repeat with Each → Add New Reminder.
- Keyboard: `D` or `⌘K` / `Ctrl+K`.

## Feedback

Feedback is welcome, especially from people whose brains work differently: what helps, what gets in the way, what's missing? Opening an issue is easiest. Please don't include private or health information, issues are public.

## License

Copyright (C) 2026 TheCocoashop

[GNU General Public License v3.0](LICENSE) or later. You may use, modify and share Headroom. If you distribute a modified version, you must make its source code available under the same license. No warranty.

Version: v1.12.2
