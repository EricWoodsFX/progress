# progress

AI project management with periodic prompts that feed progress.

**Progress** is a standalone app where you set your life's priorities as *projects*.
An AI works in the background and texts you small, well-timed micro-questions that
move each project forward. You reply in your normal channel; replies feed back into
that project's running memory. One ongoing async conversation — like texting a friend
who keeps all your projects on track. The differentiator: it reaches out to *you*.

## Prototype

`index.html` is the retro-CRT clickable prototype — a single, dependency-free,
no-build page with mock/in-memory data.

### Run it

Either open the file directly:

```
open index.html        # macOS
xdg-open index.html     # Linux
```

…or serve it (no extra installs needed):

```
python3 -m http.server 8000
# then visit http://localhost:8000
```

### What it demonstrates

- **Projects dashboard** — list of projects with status colors and the signature
  blocky 90s progress bar (🟢 on-track · 🟡 awaiting you · 🔵 new question).
- **Async question feed** — incoming AI micro-questions styled like received texts,
  with a reply box. Includes the brother's-birthday example prompt from the brief.
- **"+1 more / +4 more" mechanic** — opt-in expansion after each reply.
- **Live outstanding-question counter** — and it can *increase* after you reply,
  because the AI queues new questions based on the conversation.

### Design language

Phosphor green/amber on near-black, scanline texture, monospace type, chunky 2px
borders, and the literal blocky progress bar as the brand motif. Color carries
meaning and is used sparingly. (Falls back to a system monospace font when offline.)

> Roadmap (not yet built): auth → database → projects CRUD → scheduler →
> Telegram/email channel → model-API adapter with model switching → billing.
