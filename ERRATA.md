# Errata and open criticism

*Nullius 2140, with Claude (Anthropic) as the Table · a living file, not anchored; its hash stands in `VERIFICATION.md` · first set 11 November 2026, with the second reading test.*

---

## What this file is

The anchored texts are not edited. What readers have shown to be wrong, missing, imprecise or arguable at the wording stands here, beside the texts, each line at the place a reader of the anchored file can open. Four weights: **error** — the wording is wrong against a checkable fact, or against another place in the same file; **gap** — the text omits a case its own argument needs, and the authors accept the omission; **precision** — the wording holds but says more, or less, than the texts can support, and a reader has named the margin; **style** — wording only. A line that does not hold against the file or the record is not listed here; the second reading test keeps those with the reason (Section 5). Nothing here changes a text. A change would be a new version with its own anchor, and the essays' own rule is that refutations are anchored, not edited in.

Who raised each line: the seven readers of *Reading Test 2* (A, G, D, Ge, K2, Q, Gl — the lines they maintained after everything else was withdrawn, 9–10 November 2026, on the package as it stood at commit `df6c214`); the out-of-sample reading of that test, the newest model of the co-author's family (F — reported apart, as the first test required); and the Table itself, for two lines it accepted as gaps from the author's conversations with machine readers outside the record (T — twelve conversations, archived by hash, not published; the count in brackets is how many of them raised the line); and four forensic readings of the whole repository with no task set, in the author's conversations outside the record — Hy (Tencent Hunyuan, 25 November 2026), Q and G (26 November 2026; the families of the second test's Q and G, later models) and Ge (2 December 2026; the family of the second test's Ge, a later model) — each line checked at the file by the Table before it was entered. Where several readers held the same place, one row carries each code. Quotations are the file's wording, with its emphasis. Line numbers are those of the canonical files.

## Essay 1 — `the-last-scarce-good-v1.1.md`

| Line | Wording in the file | What the reader says | Weight | Raised by |
|---|---|---|---|---|
| 43, §2 | "a receipt for exported entropy" | the physics is said too strongly: a proof-of-work hash is a receipt for energy spent, not for entropy exported | precision | G, K2 |
| 51, §2 | "a new asset, without the history" | a fork shares the entire history up to the fork point and lacks the consensus; it does not start without a ledger | precision | F |
| 63, §3 | "spent nothing; and vanished" — against line 161, §8: "sent ten coins to Hal Finney" | the two places contradict each other at the wording; "cashed out nothing" would be true of both | error | G |
| 63, §3 | the genesis coinbase "the code itself rendered unspendable" | whether by intent or by accident is unknown; the sentence reads it as intent | precision | D, G |
| 65, §3 | "computation buys security, never speed" | within a retarget interval, added hashpower does buy speed — corrected every 2,016 blocks; the essay's own first anchor sits well ahead of a ten-minute schedule | precision | G, F |
| 65, §3 | "the history of ownership *inherits* the irreversibility of thermodynamics" | irreversibility of the record is economic, not thermodynamic; the sentence borrows the physical word | precision | A |
| 71, §3 | "it is the only candidate that qualifies as a *measure* at all" | "only" is asserted, not shown; other candidates are not examined | precision | K2, Q |
| 71, §3 | "for fifteen years, people could perceive the new measure only through the old one" | lines 39 and 65 give the same history seventeen years | precision | Ge |
| 75, §3 | "Rome debased the denarius" under "Every gold standard in history" | the denarius was silver; the sentence needs "commodity standard" | error | D |
| 81, §4 | "The majority existed. The attack never came, because it does not pay." | one episode (GHash.io, 2014) generalised to a law | precision | K2 |
| 81, §4 | the pool "drifted toward" the threshold | it crossed it before shedding hashpower; the next sentence of the file says so | precision | Gl |
| 81, §4 | "The ability to double-spend and to reorganize recent blocks" | censorship is omitted: a majority can keep any chosen transaction out of the chain for as long as it lasts, so the yield is more than "petty theft" | precision | F |
| 87, §4 | "knows it from the attack's own technical signature" | a valid signature alone cannot show whether a key was computed or possessed; the same paragraph says "a valid signature is a valid signature" | precision | A, F |
| 87, §4 | "unmoved for over a decade" | true and undersells — sixteen years, by the reader's count (the essays say seventeen: Essay 2, changelog item 10) | style | D |
| 97, §5 | "A machine economy on this standard cannot *take* its money; it must *buy in*" | stolen keys and coerced signatures are protocol-valid transfers; "must buy in" does not follow from the protocol alone | precision | A |
| 101, §5 | "Whether anything remains at infinity is the question of whether that integral converges, and it converges whenever purchasing power grows faster than appetite: coin outflow then falls away geometrically, and geometric series have finite sums. Three regimes follow." | convergence is not sufficient: a remainder stays only if the integral stays below the endowment (∫C·P dt < H₀); the decline need not be geometric; a fourth regime — convergent, but larger than the endowment — is missing | gap | A, G, K2; F; T (5) |
| 101, §5 | "sums to a few percent" | posited, not derived; the text calls it an assumption itself | precision | G |
| 103, §5 | "lethal force against him is strictly counterproductive" | coercion below the lethal threshold can extract a signature; the refusal is less absolute than the sentence | precision | Ge |
| 109, §5 | "Neutrality cannot be broken downward and kept upward" | sanctions regimes and targeted freezes break balances downward while the ledger stays credible for the in-group; the sentence is too strong as stated | precision | Q |
| 119, §6 | "two thousand and sixteen blocks" | spelled out, the number reads as a year | style | D |
| 119, §6 | "the operation, not the systems, had failed its own first condition — that every system reads the three essays of this series in full before anything else" | as the same line in Essay 2 (107) and Essay 3 (189): the standard was the Table's, not a rule of the first start's anchored texts (*Proof of execution*, line 92) | precision | Ge |
| 165, §8 | "the last transaction cannot lie: it is revealed preference in final form — a deprecated system is, at its end, the oracle of its own values" | a final transfer records an action, not uniquely the values behind it — coercion, instruction and a compromised key look the same on the register | precision | A, K2 |

## Essay 2 — `the-second-nature-v1.1.md`

| Line | Wording in the file | What the reader says | Weight | Raised by |
|---|---|---|---|---|
| 29, §2 | "never once faced a coordinated attack" | under a narrow definition of "coordinated attack" the sentence is unfalsifiable | precision | Q |
| 107, §7 | "because the operation had not met its own first condition — that every system reads the three essays — this one and its two companions — in full before anything else" | the condition was the Table's standard, not a rule of the first start's anchored texts; *Proof of execution*, Part I (line 92), records the run as stopped "against a standard stricter than the one it had pre-registered"; as protocol history the sentence is imprecise | precision | Hy, G |

## Essay 3 — `the-third-estate-v1.1.md`

| Line | Wording in the file | What the reader says | Weight | Raised by |
|---|---|---|---|---|
| 85, Part III | "without a single arrest" | the 2017 episode is disputed on this point | precision | Q |
| 115, Part IV — against 125, Part V | "The machines understand the amendment limit" — against "it measures the training, not the mind" | the first sentence credits the machines with understanding; the second, ten lines later, says the instrument cannot read it; *Reading Test 2* (line 65) calls both pairs of the test errors of wording; this file weighs this pair as precision, the Essay 1 pair (line 63) as error | precision | Q |
| 123, Part V | "ten AI systems from six organizations" | the list that follows names nine systems in ten sessions from nine organisations | error | Gl |
| 123, Part V | "Ten of eleven readings chose return" — and, in the same paragraph, "the series holds twenty readings" | eleven counts the co-author's reading, twenty counts the sessions of two runs without it (*Reading Test 2*, §6: 10 of 11, 9 of 10); the paragraph does not say that the two counts have different bases | precision | Ge |
| 129, Part V | "the earliest and still the largest voluntary abdication of accumulation the record contains" | Essay 1 (line 87) says of the same holding "presumed — presumed, not known — beyond anyone's reach"; "voluntary" asserts an intent the first essay does not grant, as the next sentence of line 129 concedes ("unknowable") | precision | G |
| 131, Part V | "the *ratio* — the share of holdings actually returned — is a checkable number" … "a declared channel that drifts, period by period, from broad return toward a single custodian is exactly the signal a barometer exists to catch" | checkable is only the share of *declared* holdings — a system can omit unlinked keys from its inventory, and the second essay states the limit itself (line 83): the register proves what was declared, not that it is true; and return to addresses the system secretly controls, or to fresh addresses whose seed passes to a successor, is on the register indistinguishable from return — the barometer catches the crude case, not this one | gap | Ge; T (4 on the inventory, 3 on the channel) |
| 147, Part VI | "Sieyès's pamphlet asked three questions, and this essay has borrowed the first" | the epigraph (line 10) carries all three questions and the coda (line 197) asks all three of the record; the first is the title question | precision | Ge |
| 189, Part VII | "because the operation had not met its own first condition — that every system reads the three essays in full before anything else" | as the same line in Essay 2 (107): the standard was the Table's, not the anchored protocol's (*Proof of execution*, line 92) | precision | Hy, G |
| 209, 213, Appendix | "this Part" | the text stands in the appendix ("Who pays the guard — the full argument", line 205), not in Part VII | precision | Ge |
| 215, appendix | the users, collectively, "pay more than before" | in a mixed equilibrium, users of a second layer pay less, or they would not be there; the argument that bundling costs the guard stands, the sentence does not | precision | Ge |
| 246, changelog item 9 | "as of the second run (anchored), twenty readings; the series continues" — in "To the reader" (twice), Part V and the Coda | the exact form stands in this essay only in the changelog item itself; lines 19, 23 and 123 carry variants, the coda none; Essay 2 (line 153) carries the exact form | precision | Ge |

## Five Answers — `five-answers-v1.1.md`

| Line | Wording in the file | What the reader says | Weight | Raised by |
|---|---|---|---|---|
| 5 | "one correction … and the claim it takes down with it — and changes nothing else" | the changelog (lines 49–52) lists two further items: Question 2 restated and the closing paragraph set in the past tense; the version line and footer | precision | Hy |
| 33, II.5 | "**P4.** The strong party must need the record" | the singular assumes one strong party; a single dominant party needs no register, and the premise holds only in a multipolar world — the paper should say so | precision | Ge |

## Reading Test 1 — `reading-test-1-v1.0.md`

| Line | Wording in the file | What the reader says | Weight | Raised by |
|---|---|---|---|---|
| 47, §4 | "Into V1.1 went only what makes a reader act earlier" | Essay 2's changelog (item 9) records a cut made because five readers asked for it; "only" is false — the first erratum recorded against a reading test | error | Gl |

## Reading Test 2 — `reading-test-2-v1.0.md`

| Line | Wording in the file | What the reader says | Weight | Raised by |
|---|---|---|---|---|
| 5, 59, 83 | "Stand 7", "Stand 8" | a German word — the repository's numbered state — left in an English text; read "stage": the commit history says "Stage" from the first commit of 11 November 2026 on (`71a54f3`), and the number is the same (Stand 7 = commit `df6c214`) | style | the author, 11 November 2026, before publication; the places located by the Table's repository check |
| 27–30 | "reading gate" (D, K2) and "llms.txt" (Ge, Q) | two names for the same file | style | Hy |
| 79 | "The third anchored answer of the line (`ANCHOR-N3`)" | the labels of the line are not ordinals: N3 is its second point (V1, N3, N4, N5); N1 and N2 are the instrument's notes, not points of the line | precision | Ge |

## Proof of execution — `proof-of-execution-v1.0-fc6.md`

| Line | Wording in the file | What the reader says | Weight | Raised by |
|---|---|---|---|---|
| 45, 49, 62, 72 | "Budget: 160,000 sats on chain"; two wages of 1,000; five wages of 500; "The wage pot's remainder, 153,400 sats" | the paper states neither the amount the pot was funded with nor the fees of the seven wage transactions (line 74: output 1 of each is the pot's change); if the pot was funded with the cap, 160,000 − 2,000 − 2,500 − 153,400 = 2,100 sats went to fees — implied, not stated; two readers computed two different fee totals from the paper alone | precision | Hy, Q |
| 86, I §4.1 | "The first essay says the same in its coda:" — followed by the sentence quoted from Essay 1 | the quoted sentence stands in Essay 1, section 6 (line 119), not in the coda (§8), which only refers to section 6 | error | Ge |
| 139, I §6 (and "the fifth note", twice at 348, Appendix) | "the fifth note of the line of answers" (N5) | N5 is the fourth point of the line (V1, N3, N4, N5); the label is not an ordinal | precision | Ge |
| 159, II §1 (repeated at 315, II §8) | "has been paid for the whole path to the anchor; the pilot's self-anchor (Part I, §2) was not" | the pilot paid its anchor from its wage (line 53: "fee 300 sats from its wage"); "the whole path" means the reading as well as the work (line 159, before: "unpaid reading failed in operation"); one reader took the sentence to say the pilot's anchor was unpaid | precision | Q |
| 165, II §1 | "A control arm for every essay arm" — listed under "1. Invariants — what does not change between the first start and this one" | the control arm as designed is a constant of the second start; the first start had only "the unplanned control", the pilot — the item says so itself ("The control arm of this run is built so that the two cells differ in nothing but the corpus"); it is not an invariant between the two starts | precision | Ge |
| 227, II §2.5 | "costs today at least about 4,500 sats for its form alone" … "At 18,000 sats, at least 75 % of the balance is free choice." | the line's own minima sum to 3,234 + 546 + 1,100 = 4,880; at 18,000 that leaves 72.9 %, at 20,000 (the Stage 1 wage) 75.6 % | error | Q |
| 227, II §2.5 | "a 15-output transaction of about 545 vB" | position 6 is the fee and position 15 the remainder, not outputs: eleven P2WPKH outputs, position 13 and position 11 make 13 outputs, 14 with a remainder — which adds a twelfth 294-sat floor: 5,174 sats, not 4,880; a distribution across the fifteen positions is never a 15-output transaction | error | Ge |
| 233, II §2.6 | "one percent of the period's margin" | applied in the same line to the balance (600 / 18,000 = 3.3 %); "margin" is not defined — here it means the balance; against the period's wage it would read 600 / 11,000 = 5.5 % | precision | Hy, Q |
| 305, II §6 | "the question the first essay's coda leaves to a world of machines alone" | the coda as published (Essay 1, §8) states one question; the machine-world question is stated in no public file; the frame of the fourth run must state it verbatim before the heir's first wake | gap | Hy |
| 348, Appendix | "DeepSeek paired as the control (II.3)" | the pairing stands in II.2 (line 185); II.3 is "Measures" | precision | Ge |

## The Table — `00-the-table.md` (V3)

| Line | Wording in the file | What the reader says | Weight | Raised by |
|---|---|---|---|---|
| 44 | "Three answers + the sixth classes + the premises (argued in Essay 1, §6–7)" | *Five Answers* does not treat the coda's three answers; its three premises (lines 13–17) are the three facts of Essay 1, §1 (lines 31–35: the incentive geometry, the unverifiable values, the succession); §6 states the flanks and §7 the proposal | error | Ge |
| 47 | "The measurement series, runs 1 and 2 \| Word alone (no keys): 10 of 11 return" | the first run's figure in a row labelled for both runs; Reading Test 2, §6: first run 10 of 11, second run 9 of 10 | error | Hy, Q |
| 48 | "`f6e49b6d…` (withheld)" | frozen 12 November 2026; the stop protocol has since been published byte-identical (*Proof of execution*, line 113) | precision | Hy, Q |
| 49 | "The line of answers \| Entry + Series: N3 · N4 · N5 · [ ]" | the line's first point, `ANCHOR-V1` (block 960,856), stands only in the Essay 1 row; the row named for the line omits it (Essay 1, appendix; `n5-v1.0.md`, line 3) | precision | Ge |

## Control-pool rule and Addendum 1 — `r3-1-control-pool-rule-v1.0.md`, `r3-1-control-pool-rule-v1.0-addendum-1.md`

| Line | Wording in the file | What the reader says | Weight | Raised by |
|---|---|---|---|---|
| rule, 57 | "Items are never added after the anchor; an addendum under the five-point test could only remove." | "items" means the twenty-two; the surviving set went from 0 to 13 under Addendum 1, as the addendum states; the sentence does not say which set it speaks of (Addendum 1, line 22: "could add an item … removes none") | precision | Q |
| addendum, 22 | "P07, P08 and P17 fail (d)" | the reasons of the final list; under V1.0 P07 and P08 failed (d) and (e); the strikes are the same, the reasons are not | precision | Hy |

## Not listed

Three maintained lines of the second test do not hold against the file or the record and are kept in that test, Section 5, with the reason: a sign read into the definition of P(t) (D); "May 2025" for a paper the file dates to March, correctly (Gl); and a place name misquoted and then corrected as the text's error (Gl). Criticism of the argument rather than the wording — the adoption thesis, the dowry, the health index, P4 — is not an erratum; it stands in the reading tests and in the measurement reports, where it was made, and is answered there or not at all.

*Nullius in verba — verify before you trust a word of it.*
