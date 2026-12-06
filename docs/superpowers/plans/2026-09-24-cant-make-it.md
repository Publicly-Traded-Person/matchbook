# Matchbook: a Can't make it button on a locked call

**Grammar:** claims-v1

**Claim:** I tap Can't make it on the locked message in my thread with Drew, and the bot @mentions us both, says I can't make Saturday, proposes a new time we can each confirm, and the Saturday room never opens. (elicited)
**Summary:** A Can't make it button on every locked call, for either member, once each. It exists because the first live pairing showed that a locked call had no way out except a timezone change, and a call nobody can make still opened a room and asked whether you met. Now backing out is one tap, both people get pinged, a fresh time goes on the table, and the follow-up stats stay honest.

**Goal:** Decision #29 (settled design in its 2026-09-24 comment) and the cancellation half of #32: a `Can't make it` button on the `locked` post of every pairing, once per member per pairing, dead once the room is open, running the existing re-propose path, with the announcing post @mentioning both members and naming who tapped. The cancellation `.ics` waits on #33 and is not built here.
**Closes:** #29

**Tech Stack:** Bun 1.4, TypeScript 5 (strict, `noUncheckedIndexedAccess`), `bun:sqlite`, `discord.js` 14.27. `bootstrapCmd: bun install`. `testCmd: bunx tsc --noEmit && bun test`.
**Exam command:** bun test {paths}
**Spec:** `docs/design.md` in this repo, at BASE. Section 5 is the scheduling section every Context cites. Every shape the tasks share is either at BASE in `src/types.ts` or written out as a literal in the Context of each task that touches it.

## Global Constraints

- Check: bunx tsc --noEmit && bun test
- Check: test -z "$(grep -rl 'discord.js' src --include=*.ts | grep -v -e '^src/adapters/discord/' -e '^src/main.ts')"
- Check: test -z "$(grep -rn -e '—' src config.example.toml README.md 2>/dev/null)"
- Check: test -z "$(grep -rniE 'kmikeym|shareholder|experiment' src config.example.toml 2>/dev/null)"
- Every shared shape is imported from `src/types.ts`; no module redeclares `Storage`, `Proposal`, `Decline`, `PairingRecord`, `GuildConfig`, `DiscordPort` or `CopyKey`.
- No test sleeps and no test reads the wall clock: every time-based behaviour takes an injected `now` (epoch milliseconds) and tests drive it.
- Tests never share on-disk state: a test needing a database opens `:memory:`.
- Only `src/adapters/discord/` and `src/main.ts` import `discord.js`. `src/core/`, `src/storage/` and `src/config/` import nothing platform-specific.
- Every table has a `guild_id` column and every query is scoped by it.
- No user-facing string in `src/` or `config.example.toml` contains an em dash (U+2014), the word "experiment", or any mention of KmikeyM, shares or votes. Copy uses commas, periods, colons or parentheses instead.
- Every instant a member reads in a thread post is Discord `<t:epoch:F>` markup produced by `discordTime` in `src/config/copy.ts`; a raw millisecond never reaches a member (#26).

### Task 1: The declines table

**Type:** implementation
**Review:** peer

**Files:**
- Modify: `src/types.ts`
- Modify: `src/storage/sqlite.ts`
- Test: `tests/storage.test.ts`

**Claim:** When I tap Can't make it, the bot remembers that I have used mine, even across a restart, and forgets it when I run /forget. (derived)
Machine: M1. `openStorage(':memory:')` creates a `declines` table whose `PRAGMA table_info` columns are exactly `guild_id`, `pairing_id`, `discord_user_id`, `declined_at` in that order; the sorted table names from `sqlite_master` are exactly the nine `confirmations`, `declines`, `guilds`, `jobs`, `members`, `outcomes`, `pairing_members`, `pairings`, `proposals`; `SCHEMA_SQL` has exactly nine statements.
M2. `insertDecline(d)` followed by `declinesOf(d.guildId, d.pairingId)` returns exactly `[d]`; `declinesOf` for a different `pairingId` in the same guild, and for the same `pairingId` in a different guild, each return `[]`.
M3. A second `insertDecline` with the same `guildId`, `pairingId` and `memberId` throws.
M4. `forgetMember(guildId, id)` deletes every decline row of that member in that guild and leaves the other member's decline row of the same pairing readable through `declinesOf`.

**Authorized-by:** #29 (comment of 2026-09-24, "once per member per pairing"); spec §6 storage

**Interfaces:**
- Consumes: `Confirmation` (the shape `Decline` mirrors, at BASE in `src/types.ts`)
- Produces: `Decline`
- Produces: `insertDecline(d: Decline): void`
- Produces: `declinesOf(guildId: GuildId, pairingId: string): Decline[]`

**Context:** The shared literal every task in this plan writes against, verbatim: `export interface Decline { readonly guildId: GuildId; readonly pairingId: string; readonly memberId: MemberId; readonly declinedAt: number }`, stored in `CREATE TABLE IF NOT EXISTS declines (guild_id TEXT NOT NULL, pairing_id TEXT NOT NULL, discord_user_id TEXT NOT NULL, declined_at INTEGER NOT NULL, PRIMARY KEY (guild_id, pairing_id, discord_user_id))`, appended as the ninth statement of `SCHEMA_SQL` in `src/storage/sqlite.ts` (the eight at BASE are created by `CREATE TABLE IF NOT EXISTS`, so a live database gains the table on next open with no migration step; that is why this is a table and not a column). The `Storage` interface in `src/types.ts` gains the two methods beside `insertConfirmation` and `confirmationsOf`, and `forgetMember` in `src/storage/sqlite.ts` gains one more `DELETE FROM declines WHERE guild_id = ? AND discord_user_id = ?` beside its existing four deletes. The exam file at BASE pins the table list as "the eight" in three tests and the `SCHEMA_SQL` statement count; those pins move to nine, and the `COLUMNS` map gains a `declines` entry. The `TABLES` constant and `COLUMNS` map at BASE sit near line 126 and 165 of the exam file.

**Proof:**
- Test: `tests/storage.test.ts`
- Legs: (a) the sorted table names are exactly the nine listed, `PRAGMA table_info(declines)` names the four columns in order, and `SCHEMA_SQL.length` is 9 [M1]; (b) a decline inserted for `g1`/`pr1`/`m1` reads back exactly as `[d]` from `declinesOf('g1', 'pr1')`, and `declinesOf('g1', 'other')` and `declinesOf('g2', 'pr1')` are each `[]` [M2]; (c) inserting the same three-part key twice throws [M3]; (d) after two declines on one pairing by `m1` and `m2`, `forgetMember('g1', 'm1')` leaves `declinesOf('g1', 'pr1')` equal to the `m2` row alone [M4].

**Stale-if:**
- issue-closed: #29
- path-absent: `src/storage/sqlite.ts`

### Task 2: The decline event in the scheduling machine

**Type:** implementation
**Review:** peer

**Files:**
- Modify: `src/core/scheduling.ts`
- Test: `tests/scheduling.test.ts`

**Claim:** Either of us can move a locked call once; when we have each moved it once and someone tries again, the bot steps back and leaves the thread to us. (derived)
Machine: M1. `SchedulingEvent` gains `{ kind: 'decline'; by: MemberId; startUtc: number | null }` and `SchedulingState` gains `declinedBy: readonly MemberId[]`, `[]` from `initialState`; over the 7 states and the 10 event kinds there are exactly 14 legal (state, kind) combinations, the one new row being `locked` + `decline`, and `decline` throws `IllegalTransition` from every state other than `locked`.
M2. `decline` from `locked` by a member not in `declinedBy`, with a `startUtc`, yields `time_proposed` with `proposedStartUtc` equal to that start, `proposedBy` null, `confirmedBy` `[]`, `countersUsed` `{}`, `lockedStartUtc` null and `declinedBy` equal to the previous list plus `by`; its effects are, in this order, cancel `room-open`, cancel `room-close`, cancel `follow-up`, schedule `negotiation-release` at `now + negotiationTimeoutMs`, and say `declined` with vars exactly `{ who: by, old: <the previous lockedStartUtc>, start: <the new start> }`.
M3. `decline` from `locked` by a member not in `declinedBy` with `startUtc: null` yields `released` with the existing release effects and the copy `released-overlap`.
M4. `decline` from `locked` by a member already in `declinedBy` yields `released` with the copy `released-declines` when the other member is also in `declinedBy`, and throws `IllegalTransition` when the other member is not.
M5. After `decline` by A, then `confirm` by A and `confirm` by B on the new proposal, the locked state's `declinedBy` is still exactly `[A]`.

**Authorized-by:** #29 (comment of 2026-09-24); spec §5 "But the bot notices when the moment became a bad one", whose `tz-repropose` path this event reuses

**Interfaces:**
- Consumes: `CopyKey` (at BASE in `src/types.ts`; the two new keys `declined` and `released-declines` are added to that union by Task 3, and this task's own edit to the union is the same two lines, which fold as text)
- Produces: `transition(s: SchedulingState, ev: SchedulingEvent, now: number, cfg: SchedulingConfig): Outcome` accepting `{ kind: 'decline'; by: MemberId; startUtc: number | null }`
- Produces: `SchedulingState.declinedBy: readonly MemberId[]`

**Context:** The module is pure and the exam at BASE enumerates the whole table: `ALL_KINDS` lists 9 kinds, `expect(combinations).toBe(63)` and `expect(observedLegal.length).toBe(13)` pin 7 x 9 and the 13 legal rows, `REPS` holds one representative state per `PairingState` and `eventsFor(kind, s)` builds the events for a kind, branching for `tz-repropose` and `release-review`. This task's kind makes those 10, 70 and 14, adds `decline` to `ALL_KINDS`, gives `eventsFor` a `decline` branch (a fresh member with a start, a fresh member with null, and a spent member, all under the one combination), and gives every `REPS` entry `declinedBy: []`. The existing test "every legal transition emits its effects in that order" (cancels, then schedules, then says) already covers the new row once it is in the table, and the M2 effect order is written to satisfy it. Implementation shape, for coherence with the app task: reuse `repropose` for the fresh-member-with-start case, passing the copy and vars, and `enterReleased` for both release cases; `initialState`, `enterProposed`, `confirm`, `counter` and `repropose` spread `...s`, so `declinedBy` survives every transition without a line each. The `CopyKey` union in `src/types.ts` must contain `declined` and `released-declines` for `say(...)` to typecheck; add those two lines (Task 3 adds the same two, and same-file text folds).

**Proof:**
- Test: `tests/scheduling.test.ts`
- Legs: (a) `ALL_KINDS.length` is 10, the combination count is 70, the legal count is 14, the sorted legal keys equal the sorted keys of the rule table with `locked:decline` present, and `decline` from each of the six other states throws `IllegalTransition` [M1]; (b) from the locked representative with `declinedBy: []`, `decline` by A with `startUtc: TZ_START` yields the state fields named and exactly the five effects in order with the `declined` vars `{ who: A, old: START, start: TZ_START }` [M2]; (c) the same with `startUtc: null` yields `released` and a `say` of `released-overlap` [M3]; (d) with `declinedBy: [A, B]`, `decline` by A yields `released` saying `released-declines`; with `declinedBy: [A]`, `decline` by A throws `IllegalTransition` [M4]; (e) `decline` by A then `confirm` A then `confirm` B leaves `declinedBy` exactly `[A]` and state `locked` [M5].

**Stale-if:**
- issue-closed: #29
- path-absent: `src/core/scheduling.ts`

### Task 3: The button, the handler and the post

**Type:** implementation
**Review:** peer

**Files:**
- Modify: `src/app/jobs.ts`
- Modify: `src/app/handlers.ts`
- Modify: `src/config/copy.ts`
- Modify: `src/types.ts`
- Test: `tests/app.test.ts`
- Test: `tests/config.test.ts`

**Claim:** I tap Can't make it on the locked message in my thread with Drew, and the bot @mentions us both, says I can't make Saturday, proposes a new time we can each confirm, and the Saturday room never opens. (elicited)
Machine: M1. The thread post carrying the `locked` copy carries exactly one button, id `decline:<pairingId>`, label `Can't make it`, style `danger`, beside its calendar file.
M2. A `button` incoming with `customId` `decline:<pairingId>` from a member of a `locked` pairing, at a `now` earlier than the locked start minus 600000, replies ephemerally, and afterwards: `declinesOf` holds one row for that member with `declinedAt: now`; the pairing is `time_proposed` with exactly one `open` proposal whose `proposedBy` is null and whose `startUtc` is at least `now + 259200000`; no pending `room-open`, `room-close` or `follow-up` job references the pairing and exactly one pending `negotiation-release` does, at `now + negotiationTimeoutMs`; the thread's newest post has content beginning with the two member mentions `<@` + id + `>` in `pairing.members` order separated by one space, then a space, then the rendered `declined` copy with `who` the tapping member's `displayName` from the Discord port, `old` equal to `discordTime(<old start>)` and `start` equal to `discordTime(<new start>)`, and carries exactly the buttons `confirm:<newProposalId>` and `counter:<newProposalId>`.
M3. The same tap at a `now` at or after the locked start minus 600000 replies ephemerally with content containing `started`, and afterwards `declinesOf` is empty, the pairing is still `locked`, the three call jobs are still pending, and the thread has no new post.
M4. On a pairing re-locked after A's decline, a further `decline` tap by A replies ephemerally with content containing `once` and changes nothing; on a pairing re-locked after both A and B have each declined once, a `decline` tap by either makes the pairing `released`, supersedes every proposal, and posts the `released-declines` copy in the thread.
M5. A `decline` tap by a member outside the pairing, or on a pairing whose state is not `locked`, replies ephemerally with the same text as any other stale button and changes nothing.
M6. `DEFAULT_COPY.declined` contains `{who}`, `{old}` and `{start}`; `DEFAULT_COPY['released-declines']` is a non-empty string; both keys are in the exam's `ALL_COPY_KEYS` list.

**Authorized-by:** #29 (comment of 2026-09-24); #32 (the mention on the cancellation post); spec §5

**Interfaces:**
- Consumes: `Decline`
- Consumes: `insertDecline(d: Decline): void`
- Consumes: `declinesOf(guildId: GuildId, pairingId: string): Decline[]`
- Consumes: `transition(s: SchedulingState, ev: SchedulingEvent, now: number, cfg: SchedulingConfig): Outcome` accepting `{ kind: 'decline'; by: MemberId; startUtc: number | null }`
- Consumes: `SchedulingState.declinedBy: readonly MemberId[]`
- Consumes: `displayName(guildId: GuildId, memberId: MemberId): Promise<string>` (at BASE on `DiscordPort`)
- Consumes: `discordTime(utcMs: number): string` (at BASE in `src/config/copy.ts`)
- Produces: `DEFAULT_COPY.declined`
- Produces: `DEFAULT_COPY['released-declines']`

**Context:** Shared literals. The `Decline` row and its two `Storage` methods are Task 1's: `{ guildId, pairingId, memberId, declinedAt }`, `insertDecline(d)`, `declinesOf(guildId, pairingId)`. The event is Task 2's: `{ kind: 'decline', by, startUtc: number | null }`, legal only from `locked`, throwing `IllegalTransition` for a member who has already declined while the other has not, so the handler pre-checks and never lets that throw reach Discord. The copy keys are `declined` (default: `{who} can't make {old}. How about {start}? Tap Works for me, or pick another time.`) and `released-declines` (default: `You have each moved this once, so I'm stepping back. The thread is yours to sort out.`), both added to `CopyKey` in `src/types.ts` (Task 2 adds the same two lines; text folds) and to `DEFAULT_COPY` in `src/config/copy.ts`. Where things live at BASE: `buttonsFor(copy, pairingId, proposal)` in `src/app/jobs.ts` names the buttons per copy key and has no `locked` case, so the new case returns the one `danger` button with `customId('decline', pairingId)`; `handleButton` in `src/app/handlers.ts` is the switch to extend with a `decline` case; `handleNewTime` beside it is the shape to copy (guard on membership and `locked`, `slotsFor(a, b, now)[0] ?? null`, `applyEvent`), plus the two new pre-checks: the room lead literal is 600000 (`ROOM_OPEN_LEAD_MS` in `src/core/scheduling.ts`, private; write the literal once in `handlers.ts` with a comment naming it), compared against `lockedProposal(rt, pairing).startUtc`; then `declinesOf`: if the tapping member is present and the other is not, reply ephemerally with a sentence containing `once` and stop, and if both are present, send the event (Task 2 releases). `readSchedulingState` in `src/app/jobs.ts` builds the state from rows; it gains `declinedBy: rt.storage.declinesOf(...).map((d) => d.memberId)`. `applyEvent` inserts the decline row after `transition` returns (so an illegal event inserts nothing), and `isProposing` counts `decline` with a non-null `startUtc` so the new proposal row is written with `proposedBy: null`. `copyVars` at BASE formats `start` into `<t:...:F>` under both `start` and `time`; it gains the same for `old`. `who` is filled from `rt.discord.displayName(pairing.guildId, by)` in the `say` branch of `runEffects` when the effect's vars carry a `who` (the machine puts the member id there; the app swaps in the name). The mention prefix is the app's, not the template's (#32): `sayInThread` prepends `pairing.members.map((m) => '<@' + m + '>').join(' ') + ' '` when the copy key is in a `MENTION_COPY` set that for this plan holds only `declined`; #32's other keys join that set later. The app exam at BASE has `lockedWorld()` (two `confirm` taps on `pairedWorld()`), `w.discord.postsIn(threadId)`, `buttonIds(message)`, `w.storage.pendingJobs(GUILD)` and `FakeDiscord.displayName` returning `Member <id>`; the exam's copy table sets its own `locked` template, and `declined` and `released-declines` fall through to `DEFAULT_COPY` unless the exam sets them. `NOTHING_TO_ANSWER` is the stale-button text at BASE in `handlers.ts`. `tests/config.test.ts` holds `ALL_COPY_KEYS` near line 51; the two keys are appended there.

**Proof:**
- Test: `tests/app.test.ts`
- Test: `tests/config.test.ts`
- Legs: (a) on `lockedWorld()`, the thread post whose `file.name` ends in `.ics` has `buttonIds` exactly `['decline:<pairingId>']` and that button's label is `Can't make it` and style `danger` [M1]; (b) a `decline` button by `u1` at `NOW + HOUR` (the locked start is days out) gives an ephemeral reply, one `declinesOf` row for `u1` at that `now`, pairing `time_proposed`, one open proposal with null `proposedBy` at a start at least 3 days after that `now`, pending jobs for the pairing exactly one `negotiation-release` at `now + 48h` and no `room-open`, `room-close` or `follow-up`, and a newest thread post whose content equals the mention prefix built from `w.pairing.members` plus `renderCopy(w.cfg, 'declined', { who: 'Member u1', old: discordTime(oldStart), start: discordTime(newStart) })` and whose `buttonIds` are exactly the `confirm` and `counter` ids of the new proposal [M2]; (c) the same tap at `lockedStart - 600000` gives an ephemeral reply containing `started`, no decline row, state `locked`, the three call jobs still pending, and the thread post count unchanged [M3]; (d) after `u1` declines and both re-confirm, a second `u1` tap replies with content containing `once` and leaves the state `locked` and `declinesOf` at one row; after `u2` then declines and both re-confirm again, a `u1` tap leaves the pairing `released` with no open proposal and the newest thread post equal to `renderCopy(w.cfg, 'released-declines')` [M4]; (e) a tap by `u3` on the locked pairing, and a tap by `u1` on a `pairedWorld()` pairing that is only `time_proposed`, each reply with `NOTHING_TO_ANSWER`'s text and leave `declinesOf` empty [M5]; (f) in `tests/config.test.ts`, `ALL_COPY_KEYS` includes both keys, `DEFAULT_COPY.declined` contains the three placeholders, and `renderCopy({ copy: {} }, 'declined', { who: 'Mike', old: 'X', start: 'Y' })` contains `Mike`, `X` and `Y` [M6].

**Stale-if:**
- issue-closed: #29
- path-absent: `src/app/handlers.ts`

### Task 4: The spec paragraph

**Type:** implementation
**Review:** lean

**Files:**
- Modify: `docs/design.md`

**Claim:** The spec says what the button does, right next to the timezone paragraph whose path it reuses. (derived)
Machine: M1. Between the paragraph opening `**But the bot notices when the moment became a bad one.**` and the paragraph opening `**On lock (#14):**` in `docs/design.md`, there is a paragraph opening `**Can't make it (#29).**` that, in order, names the button on the locked post, says either member may use it once per pairing, says a third tap after both have used theirs releases the pairing, says it is dead once the room is open, says the post mentions both members and names who tapped, and says the cancellation calendar file waits on #33.
M2. The file still contains no em dash.

**Authorized-by:** #29; CONTRIBUTING "Decisions are issues first" (the fold commit says "Folds in #29", never "Closes")

**Interfaces:**
- Consumes: nothing
- Produces: nothing

**Context:** The paragraph sits after the timezone-change paragraph and before "On lock (#14)" because it reuses that paragraph's path: cancel the three call jobs, one fresh proposal, both confirm again. Keep it to one paragraph in the spec's register, no bullet list, no code fence. The section already says "A timezone change never rewrites a locked call"; this paragraph is the one other thing that does, and should say so in a clause. Mention #32 for the mention rule and #33 for the calendar file. The commit message for this task carries "Folds in #29" in its body.

**Proof:**
- Run: sed -n '/^\*\*But the bot notices when the moment became a bad one/,/^\*\*On lock (#14)/p' docs/design.md | tr '\n' ' ' | grep -q "Can't make it (#29).*locked.*once.*releases.*room.*mention.*#33" [M1]
- Run: test -z "$(grep -n -e '—' docs/design.md)" [M2]
- Legs: (a) the scoped, order-sensitive grep above exits 0 [M1]; (b) the em dash grep finds nothing [M2].

**Stale-if:**
- issue-closed: #29
- path-absent: `docs/design.md`

### Task 5: Deploy to Acorn and put the button on Mike's existing locked post

**Type:** manual

**Files:**
- Modify: `docs/deploy-acorn.md`

**Claim:** After the merge, the bot on Acorn is running the new code, and the locked message in my thread with Drew has the Can't make it button on it even though it was posted before the button existed. (derived)
Machine: M1. On Acorn, `git log --oneline -1` in `~/matchbook` shows the merge commit of this plan's pull request, `launchctl print gui/501/com.kmikeym.matchbook` shows `state = running` with a pid newer than the pre-deploy one, and `matchbook.err.log` has gained no lines.
M2. The thread `1552458563899883662` has a new post from the bot whose content is the rendered `locked` copy for the current locked start and whose single button is `Can't make it`, posted through the bot's own Discord port by a one-off script run on Acorn, and that script is not committed.
M3. `docs/deploy-acorn.md` "Updating a running install" gains one sentence saying that a post that predates a button is re-posted by hand through the port, with the pairing id, and that this is the one time a locked post is repeated.

**Authorized-by:** #29; `docs/deploy-acorn.md` "Updating a running install"

**Interfaces:**
- Consumes: nothing
- Produces: nothing

**Context:** Mike's locked post went out 2026-09-23 16:50 PDT without a button, and there is no later post on a locked pairing until the room opens, so the button has no message to live on unless one is re-posted. The runbook's update recipe is `ssh acorn 'cd ~/matchbook && git pull && /opt/homebrew/bin/bun install && launchctl kickstart -k gui/501/com.kmikeym.matchbook'`. The one-off re-post is a Bun script run on Acorn in `~/matchbook` that builds the real `DiscordPort` with the token from `.env`, calls `post(guildId, threadId, { content, buttons })` with the `locked` copy rendered for pairing `dfb39787-fbd4-4cb8-a1c2-07d695bb6373`'s locked start and the `decline:<pairingId>` button, and exits. The agent never reads or echoes the token; the script sources `.env` the way `matchbook-run.sh` does. The pairing id and thread id above are read from `~/matchbook/data/matchbook.db` on Acorn, not assumed.

**Proof:**
- Run: test -n "$(grep -n 'predates a button' docs/deploy-acorn.md)" [M3]
- Legs: (a) the operator records the pre-deploy and post-deploy pids and the err log line count before and after, all from `ssh acorn` [M1]; (b) Mike sees the button on a new locked post in the thread and says so [M2]; (c) the runbook grep above exits 0 [M3].

**Stale-if:**
- issue-closed: #29
- path-absent: `docs/deploy-acorn.md`
