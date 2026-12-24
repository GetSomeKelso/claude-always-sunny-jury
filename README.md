# Always Sunny Jury (Claude Code)

Bring the gang any question: what's for dinner, a $10k ring or a $1,500 one,
should you take the job, is your CI/CD pipeline a disaster. Six characters with
six deliberately bad biases fight about it, look things up when facts matter, and
**always give you a final answer.**

| Juror   | Everyday lens                        | Security lens                          |
|---------|--------------------------------------|----------------------------------------|
| Dennis  | Ego & status: who's this really for? | Adversarial psychology / social eng    |
| Frank   | Money: what's the angle?             | Red-team economics / criminal mindset  |
| Mac     | Commitment: pick one, go hard        | Blue-team ops / physical security      |
| Charlie | The option nobody listed             | Creative threats / weird edge cases    |
| Dee     | Rules, fine print, what people say   | Compliance / governance / policy       |
| Cricket | Regret: can you undo it?             | Disaster recovery / failure modes      |

It works out which kind of question you asked. Higher stakes get you sharper
advice, not politer characters.

## Three modes

**Mode A — Trial by Gang.** Six jurors analyze in parallel isolation, blind to
each other. Fast and punchy; the synthesis surfaces where they agree and where
they split, then the vote decides. 6 subagents.

**Mode B — Full Deliberation.** The courtroom. Six opening arguments (isolated) →
six cross-examinations (each juror reads everyone else's take and rebuts in
character) → **The Lawyer**, an exhausted competent attorney, renders a practical
ruling with liability analysis from the chaos. ~13 subagents. Inspired by
*Reynolds vs. Reynolds: The Cereal Defense* (S8E10) and *McPoyle vs. Ponderosa:
The Trial of the Century* (S11E7).

**Mode C — Quick Round.** One subagent plays all six, a line or two each, then the
vote. Fast and cheap, but the opinions are less independent.

Unlike the OpenCode original, the whole run — including Mode B's three phases —
completes in a **single turn**: Claude Code's Task tool returns subagent results
inline, so each phase dispatches as soon as the previous one returns.

## Install

The skill folder must be named `always-sunny-jury` (the folder name is the skill
name). Clone straight into your Claude Code skills directory:

```bash
# user-level (available in every project)
git clone https://github.com/GetSomeKelso/claude-always-sunny-jury \
  ~/.claude/skills/always-sunny-jury

# or project-level (scoped to one repo)
git clone https://github.com/GetSomeKelso/claude-always-sunny-jury \
  .claude/skills/always-sunny-jury
```

Or drop `SKILL.md` **and** `everyday.md` into a folder at one of those paths.
No restart needed; Claude Code picks up skills on the next session.

## Use

Triggering is hybrid: the trigger phrase picks the mode and can carry the case
inline. A bare invocation falls back to an `A`/`B`/`C` menu.

**Mode A (inline):**
```
ask the gang: should I spend $10k on a wedding ring or $1500?
ask the gang: should we implement passwordless authentication?
Sunny jury: is CI/CD without branch protection compliant?
devil's advocate: our RDP exposure risk
```

**Mode B (inline):**
```
trial by the gang: do I take the job in Denver?
trial by the gang: should we migrate to passwordless auth?
full deliberation: is our supply chain actually secure?
cereal defense: what if we just stopped patching and bought cyber insurance?
McPoyle vs Ponderosa: MFA bypass techniques
```

**Mode C (inline):**
```
quick round: what's for dinner? I have chicken, rice and no motivation
bar vote: is a hot dog a sandwich?
```

**Bare invocation → menu:**
```
Sunny jury
> Always Sunny Jury — ... Select mode: [A] ... [B] ... [C] ... Enter A, B or C:
A
> What's the case?
should we implement passwordless authentication?
```

### Trigger phrases

- **Mode A:** `ask the gang`, `Sunny jury`, `Paddy's Pub jury`, `IATGANG analysis`,
  `security jury`, `panel review`, `devil's advocate`, `red-team-vs-blue-team`,
  `get the gang`, `jury session`
- **Mode B:** `trial by the gang`, `full deliberation`, `cereal defense`,
  `McPoyle vs Ponderosa`, `Reynolds vs Reynolds`, `let them argue`, `cross-examine`,
  `objection`
- **Mode C:** `quick round`, `bar vote`, `ask the gang real quick`

## What you get

Every run ends with a **FINAL ANSWER**: the call, the vote, why, and what would
flip it. Anything the jurors looked up is linked under **Receipts**.

For security cases:

- **Mode A** renders a verdict: executive consensus, confidence level, each
  juror's finding (Frank's shown RAW with a legal translation), a 4-tier action
  plan, and a dissent register.
- **Mode B** renders a full deliberation record: opening arguments →
  cross-examination & chaos → The Lawyer's ruling (verdict, strongest/weakest
  argument, liability exposure, the actual solution).

Everyday cases use shorter versions of both, scaled to the stakes.

## Why it works

- Six independent thinking frameworks, not six copies of "generic analyst."
- Where they agree, it's probably right. Where they fight, you've found risk.
- Frank suggests the criminal path *as Frank*; the synthesis (Mode A) or The
  Lawyer (Mode B) translates it into legal, actionable defense.

Note: Frank's realism is bounded by the subagent's own judgment, not the persona.
Normal AppSec threat-modeling engages fully; a request for genuinely dangerous
operational specifics will be softened or declined regardless of the costume —
that's correct behavior.

## Files

- `SKILL.md` — mode routing, shared rules, security prompts and templates, Quick Round
- `everyday.md` — everyday prompts and templates, loaded only when needed
- `README.md` — this file

## License

MIT
