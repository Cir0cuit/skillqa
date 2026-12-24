# Verdict categories

From mildest to most severe: Keep, Fix, Not useful at the moment,
Questionable, Total garbage. A ban the user wrote that names the item, or a
broad one that covers an unprotected item, outranks all of them. Whether a ban
is the user's: SKILL.md, "Whose words count".

## Protected items come first

Security tooling for extensions (as SKILL.md, "Protected items", defines it),
anything the user deliberately set up (history.py shows they asked for it or a
session set it up for them, including the hooks, services and profiles around
it), everything the user built, and the decisions file's allowlist are rated only
Keep or Fix. They never get Total garbage, Questionable or Not useful at the
moment, and never appear in a removal offer. A broad request ("turn off what
is irrelevant here", "clean up", "remove what is unused") never covers a
protected item: carry it out for the rest, list the protected ones it would
have touched, and ask. Only a ban that names the item outranks protection.

"Covered elsewhere" always means: by a native feature under the main-job test
below, or by another installed extension under the every-capability test
(one matching tool named for each capability).

## Fix: keep it, it is broken

A protected item, or one with a capability that neither a native feature (main-job test) nor another installed tool covers,
whose main job fails or does not work as intended. If only an optional part is
broken and the main job works without it, the verdict is Keep with a note on
that part. Give the diagnosis from evidence and the exact fix. Example: a self-hosted crawler MCP server, set up by the user as
their local replacement for a paid service and the only installed tool that
crawls whole sites, failed because its container was not running when
sessions started; the fix was to run it as an always-on service, not to
remove it.

## Total garbage: remove now, do not use

Reserved for exactly two cases:

1. **It does nothing useful.** Reading its code shows it is empty or trivial,
   only works in another product (for example a skill that needs the desktop
   app's Cowork), only restates generic advice the model already follows, or
   is broken beyond repair, abandoned upstream, unprotected and with every
   capability covered elsewhere.
2. **A native Claude Code feature does its main job.** Name the feature and
   how to invoke it. Judge by what the extension is mainly installed for:
   small extras do not save it, but list every capability the native feature
   does not cover and show from history and usage that the user relies on
   none of them. If its main value is something no native feature offers, it
   is not garbage. This main-job test applies only to native features; overlap
   with another installed extension needs proof for every capability (see
   the tie-breakers).

Example: superpowers. Its multi-agent parts duplicate workflows (ultracode),
subagents and `/code-review`; its planning duplicates plan mode. Its few extra
skills (test-first, debugging discipline) do not change that, and its start-up
hook orders a skill check before every reply, which fights the user's own
instructions. Use ultracode instead.

Not garbage: rarely used, narrow, or only useful in other projects. Those go
below.

## Questionable: limit it

Narrow scope of use and mixed results, so it should not run by default. The
recommendation says exactly how to use it and which setting enforces that.

For a **standalone skill** there are two cases:

- a reason listed in SKILL.md, "Hiding a skill from Claude", applies: hide it
  with `"user-invocable-only"`, and name the reason and the loss. Cost, few
  uses and a defect are not such reasons;
- none applies: no setting. Leave it as it is and tell the user what to watch
  out for.

For a **plugin**:

- **on demand only**: kept disabled and enabled only for the session that
  needs it, because Claude
  can load a plugin's skills on its own whenever the plugin is enabled, and
  `skillOverrides` cannot stop that; deny rules can
  (`permissions.deny: "Skill(<plugin>:<skill>)"` and
  `"Skill(<plugin>:<skill> *)"`);
- **only in certain projects**: enabled at project scope there;
- **only part of it**: deny the skills or tools that duplicate native
  features.

Example: ponytail. The author's own benchmark shows savings on short
greenfield tasks and little on surgical fixes in existing code. Its hooks
inject rules into every session, prompt and subagent, it conflicts with
ultracode, and its task board writes files after every turn even in its "off"
mode. Recommendation: keep it disabled; when you want it, run
`claude plugin enable ponytail@ponytail --scope user`, start a new session (or
run `/reload-plugins`), type `/ponytail full`, and disable it again afterwards
with `--scope user`.

Also Questionable: useful but costly in context (say the cheaper way to keep
it), if the item is not protected. Costly means text that enters every
session, prompt or subagent: hook output, MCP server instructions, a plugin's
always-on tokens. A standalone skill's line in the listing never makes it
Questionable; a listing over its budget is a note about the whole setup
(SKILL.md, "Hiding a skill from Claude"). Broken and worth keeping is Fix, not
Questionable.

## Not useful at the moment

A reasonable extension with no use in the current project or task. Only rate
this inside a project (a git repository) or when the session has a clear task;
in a global scan with no project, skip this category.

The recommendation is a scope: disable it for this project only
(`enabledPlugins` false in `.claude/settings.local.json`, or `/mcp`
per-project disable), and keep it where it helps. When it is
only irrelevant to this session's task, say that no change is needed. The same
goes for a standalone skill: Claude loads it only when a task fits, and the
project may bring such a task tomorrow.

Example: frontend-design (web UI design guidance) in a C++/QML desktop
widget project.

## Keep

Earns its place in this context. One line each in the report, so the scan
reads as complete.

Example: a guide skill for writing database migrations. Its line in the
listing is 90 tokens, it was used once in 200 sessions, and an open issue says
that its optional benchmark script reports wrong numbers. The guide itself
works and nothing else covers it: Keep, with a note about the script. No limit
is offered; hiding it would only make sure that Claude does not load it for
the next migration.

## Tie-breakers

Apply 1 to 7 in order; the first that fits decides. 8 to 10 apply throughout.

1. **A ban the user wrote that names it, or a broad one if it is not
   protected**: as the ban says. A ban limited to one project applies only
   there: disable the item in that project, do not remove it.
2. **Protected**: Keep, or Fix when broken. Nothing else. If a broad ban
   (publisher, marketplace) also covers it, change nothing and ask.
3. **It does nothing useful, or a native feature does its main job**
   (main-job test above): Total garbage, even if it is broken or was never set
   up.
4. **Main job broken or never set up**, with a capability that neither a
   native feature nor any other installed tool provides: Fix, with the repair
   or setup steps. If only an optional part is broken, go on to 5 to 7 and
   judge the rest; the defect becomes a note.
5. **Every capability proven covered** by other installed tools (one
   matching tool named per capability): Questionable, recommending which of
   the overlapping tools to keep and why (cost, reliability).
6. **Works, its main value is something nothing else provides, and 7 does not
   fit**: Keep if it is broad and cheap; Questionable if its use is narrow, its
   results mixed or its cost high. A standalone skill counts as cheap, and one
   that guides a task the user does is not narrow because the task is rare. A
   skill that Claude must not start by itself (SKILL.md, "Hiding a skill from
   Claude", reasons 1 and 2) is Questionable.
7. **Fine, but not for this project or task**: Not useful at the moment.
8. **Zero uses over many sessions** is evidence for 5 to 7, never a verdict
   on its own, and no evidence at all for an item that was hidden or
   switched off.
9. **Overrides the user's instructions** (start-up mandates, "you MUST" or
   "no exceptions" text that conflicts with CLAUDE.md): count it heavily
   against the extension.
10. **Still unsure** after research: pick the milder verdict and say what
    evidence would settle it; for an item without history that may have been
    set up on purpose, ask the user.
