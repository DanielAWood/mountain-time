# Session record — schema and field rules

The shape of `session.json` and what each field means. Read this before the first write, and again when you reach a field you have not written before.

The session directory and when to write are in **Session record** in `SKILL.md`; this file is the schema only.

```json
{
  "schemaVersion": 1,
  "unitOfWork": "", "issueUrl": null, "mode": "supervised | unsupervised",
  "worktree": "created | in-place",
  "repo": "", "branch": "", "baseSha": "",
  "config": { "code-review": "", "clarity-review": "" },
  "startedAt": "<ISO 8601>", "updatedAt": "<ISO 8601>", "endedAt": null,
  "status": "in-progress | done",
  "rotateImpl": false,
  "implAgent": "<current agent id>",
  "implRotations": [ { "beforeRound": 4, "contextTokens": 162026, "gaps": 2 } ],
  "questions": [
    { "phase": "implementation | round-<n> | verification", "askedBy": "impl | shepherd",
      "question": "<verbatim>", "answer": "<verbatim>", "answeredBy": "user | shepherd",
      "chain": null }
  ],
  "rounds": [
    { "n": 1, "kind": "code-quality | clarity | verification", "skill": "",
      "shaBefore": "", "shaAfter": "", "tests": "<pass/fail + command>",
      "cancelled": false, "scopeNote": null,
      "findings": [
        { "id": "<round>.<index>", "short": "", "severity": null, "finding": "<verbatim>",
          "implRecommendation": "accept | reject | modify", "implReason": "<verbatim>",
          "decision": "accepted | rejected | modified | deferred", "decidedBy": "user | shepherd",
          "defectScope": "instance | class | class-declined | null", "sweptSites": null,
          "reason": "", "escalated": false, "reraiseOf": null, "causedBy": null,
          "chainRoot": false,
          "failingTest": null, "invariant": null,
          "remedyChecks": {
            "pins": [ { "test": "", "line": "<path:line>", "mutation": "", "failed": true } ],
            "guards": [ { "site": "<path:line>", "arms": [ { "arm": "", "reachedBy": "<input, or why none>" } ] } ],
            "remedyHome": null },
          "revisit": false }
      ] }
  ],
  "stopReason": "clean | thrash | disproportionate | user-requested | cap",
  "retro": {
    "skill": "session-retro",
    "skipped": false,
    "skipReason": "no-retro-flag | skill-not-installed | unusable-output | null",
    "ranAt": "<ISO 8601> | null",
    "findings": [
      { "id": "retro.1",
        "category": "process", "proposedCategory": false,
        "short": "", "finding": "", "evidence": "", "cost": "",
        "target": { "repo": "", "artifact": "" },
        "proposedAction": "issue",
        "decision": "accepted | rejected | deferred | null",
        "decidedBy": "user | shepherd | null", "reason": "" },
      { "id": "retro.2",
        "category": "<coined kebab-case slug>", "proposedCategory": true,
        "short": "", "finding": "", "evidence": "", "cost": "",
        "target": { "skill": "", "artifact": "" },
        "proposedAction": "issue",
        "decision": null, "decidedBy": null, "reason": "" }
    ],
    "escalations": [
      { "refs": ["q<n>", "<round>.<index>"], "short": "",
        "prevention": "lookup | research | prototype | rule | none",
        "action": "", "finding": "retro.<n> | null" }
    ]
  },
  "outcome": { "finalSha": null, "pushed": false, "pr": null,
               "trackerChanges": [ { "action": "comment | edit | create", "title": "", "url": null, "status": "proposed | done | declined" } ] }
}
```

## Impl agent

- `rotateImpl` is whether the user passed `--rotate-impl`. When it is `false`, `implRotations` stays empty.
- `implAgent` is the ID of the agent that owns the code now. Read it from here after a compaction rather than from memory: messaging a replaced agent puts two owners on one worktree.
- `implRotations` has one entry per handover, in order, and is empty when there were none. `beforeRound` is the `n` of the round that follows it. `contextTokens` is the outgoing agent's last `subagent_tokens`, or `null` if the notice had none. `gaps` counts the questions about the earlier work the new agent had to ask, which is how many things `decisions.md` should have said and didn't.

## Findings

- `short` is what a later reviewer receives as an already-decided finding, so write it as a claim about a place: "the `!isReady(first)` re-check at `manifest.ts:42` is redundant", never "`parseManifest`" or "the manifest parser".
- `reason` is yours to author, and it is read by the Impl agent as an instruction. Write it to say *which* defect to fix and how far to go — not as finished prose that can be pasted into the file under review. A reason written in the artifact's own register tends to arrive in the artifact almost verbatim, and then it is the next round's finding, authored by the shepherd and read by nobody before it landed.
- `reraiseOf` is the `id` of an earlier finding this one repeats or reverses; set it whenever you spot one, since it is how thrash shows up in the record. Point it at a **finding** id. When the thing this finding follows from was a question rather than a finding, leave it `null` and name the question in `reason` instead — a link to the nearest-looking finding makes the chain unreconstructable, which is worse than no link.
- `causedBy` is the `id` of the accepted finding whose remediation introduced this finding's defect. It is a different link from `reraiseOf`: a re-raise repeats or reverses an earlier claim, while `causedBy` says the earlier *fix* wrote the bug. A real-bug reversal sets both. Following `causedBy` back gives the fix-of-fix chain that **Fix-of-fix chains** in `SKILL.md` counts, so set it on every finding the Impl agent traces to an earlier remediation, and only then. A guess breaks the chain the same way a wrong `reraiseOf` does.
- `chainRoot` is `true` on a finding whose remediation is a redesign approved under **Fix-of-fix chains**, and `false` on every other finding, including one patched once more. If one redesign remediates several findings, set it on each. **Chain length, and any statistic built on it, is measured from the latest root**: follow `causedBy` back from a finding, stop before the first earlier finding with `chainRoot: true`, and count the findings passed, including the one you started from. The root isn't counted, so the first finding in redesigned code has length 1. The root itself still ends the chain that led to it. The root inherits every invariant recorded behind it, so keep following `causedBy` past it to list them. A record without this field has no roots.
- `failingTest` and `invariant` are set on every accepted correctness fix, from the Impl agent's report. `failingTest` names the test that failed on the pre-fix code. `invariant` is one sentence saying what must always hold. Both are `null` for any finding that isn't a correctness fix. If no failing-first test could be written, leave `failingTest` `null`, give the cause in `reason`, and treat it as the escalation `SKILL.md` describes.
- `remedyChecks` holds the Impl agent's remedy checks for an accepted or modified finding remediated in a code-quality round, recorded once every check passes; it is `null` for any other finding. `pins` has one entry per test added or changed, with the line it pins, the mutation tried and whether the test failed — every entry you record says `true`, because one that didn't went back to the Impl agent. `guards` has one entry per narrowing or guard added, with each arm and the input that reaches it, or why none can. `remedyHome` is set on a `class` finding: the one `path:line` where the remedy now lives, next to the sites in `sweptSites`. Either array may be empty when the remedy added no test or no guard; record it empty rather than leaving the field out, so the record says the check had nothing to cover.
- `defectScope` records the **Class findings** call: `instance`, `class` (swept — list the sites in `sweptSites`), or `class-declined` (a class narrowed to one site on purpose, with the reason in `reason`). It is `null` for a finding that was not accepted. A `class-declined` entry is passed to later reviewers like any other decided finding, so the narrowing is visible rather than re-raised.
- `revisit` marks a rejected or deferred finding worth coming back to.

## Questions

- A question has no id field. Refer to one as `q<n>`, its 1-based position in `questions`, so append to the array and never reorder it.
- `askedBy: "shepherd"` marks a question you raised yourself rather than one relayed from the Impl agent. A fix-of-fix escalation and a **Proportionality** check are both examples. With `answeredBy: "shepherd"` it is one you raised and settled yourself in unsupervised mode, and the answer says what settled it.
- `chain` is set only on a fix-of-fix escalation. It holds the chain's finding ids, oldest first, ending with the finding that reached the limit, e.g. `["3.C4", "4.1", "5.1a"]`. After a redesign it starts with the first finding after the latest root and leaves the root out, so its length is the chain length. It is `null` on every other question.

## Rounds

- `cancelled` on a round means the rounds were stopped while that round was in flight. Its findings are whatever had arrived — set `revisit: true` on all of them, leave `implRecommendation` and `decision` as they stand, and say in `scopeNote` what had and hadn't reported. **A cancelled round's finding count is not comparable to a completed round's**, and `scopeNote` is also where to say when a round was deliberately scoped differently from a fresh sweep.
- `stopReason` is the cause the rounds ended, and the five values are not interchangeable — the retro keys on it. `clean` is a round that produced nothing actionable. `thrash` and `cap` are as **Code quality rounds** describes. `disproportionate` is a stop under **Proportionality**; when you decided it yourself in unsupervised mode, the `questions` entry for it (`askedBy` and `answeredBy` both `"shepherd"`) carries the criteria you checked and the evidence each held on. `user-requested` is the user stopping the rounds for any other reason. A stopped session recorded as `clean` tells the retro the loop converged when it did not; if none of the five fits, use the closest and say why in the round's `scopeNote` rather than inventing a sixth value.
- Verification has no findings of its own; record it as a round with its result in `tests` and any bugs it found as accepted findings.

## Retro

- `retro` is always written, even when the retro is skipped, so the record says the retro didn't run rather than leaving it unanswered. A skip is exactly `"skipped": true`, `"ranAt": null`, empty `findings` and `escalations` arrays, and one of three `skipReason` values — `no-retro-flag` (the user passed `--no-retro`), `skill-not-installed`, or `unusable-output` (it ran but returned nothing you could record). Those three are the whole set; `ranAt` carries a timestamp exactly when `skipped` is false. **A retro that ran and found nothing is not a skip**: it is `skipped: false` with an empty `findings` array, and the report says so differently. Write the block as soon as the retro agent returns (or as soon as you know it is skipped), set `updatedAt`, and write it again once the findings are decided.
- `target` is one shape or the other, never both keys: `{ "repo", "artifact" }` for an artifact in the work repo, `{ "skill", "artifact" }` for one inside a skill that isn't — the second entry above shows that arm. The tracker step branches on which key is present, so copy whichever the retro sent rather than normalising it.
- Between the retro returning and its findings being decided in **Done**, `decision` and `decidedBy` are `null`: that is the state the record is written and rendered in, so they are nullable rather than absent.
- `retro.findings` come back from the retro as JSON, in rank order; store them in that order, which is what the `#` column and each `retro.<n>` id mean. Copy the retro's fields across unaltered — `reason` is the one field you author, and the rule below binds it.
- `retro.escalations` has one entry per time the session stopped for the user, in session order, copied across unaltered. `refs` lists the question and finding ids that record that one stop; `finding` is the retro finding that proposes the prevention, if any. The entries carry no decision. An empty array on a retro that ran means nothing was escalated; records written before this field existed lack it.
- The retro's fields are the exception to recording verbatim text: they must contain no quoted finding, answer, tool output or file contents — see **Session retro**. That includes the `reason` you write when deciding one.
