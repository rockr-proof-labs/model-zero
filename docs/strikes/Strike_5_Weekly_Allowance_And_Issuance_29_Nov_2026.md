# Strike Note 5 — the weekly allowance does not bound issuance

**Date:** 29 November 2026
**Against:** `ModelZero.lean` v0.2.1 at commit `3d2d767` (line numbers below are from that file)
**Raised by:** David Clancy, in design review of the application's funding step; written up by Claude (AI assistance) at his direction
**Status:** submitted for ruling. No definition has been changed. Nothing here is to be implemented until the chief architect rules in writing.

**How far this has been checked.** Every finding below is from reading the definitions. None is kernel-checked: the Lean toolchain could not be installed in the session that wrote this note. Under `CONTRIBUTING.md` a strike should carry a kernel-checked counterexample where it can. The first task for whoever takes this up is to produce one for each item on the unchanged file, as was done for Strike 3, and to say so here if any item does not survive the kernel.

## Summary

The design intends that a person's weekly allowance (18,000) bounds the new coin their bids can cause to be issued in that week. Model Zero v0.2.1 does not enforce that bound. Four separate definitions let issuance exceed it. Item 5a is the one found in review; 5b, 5c and 5d were found while writing 5a up and are put to the chief architect as questions.

None of the 18 proved statements is false. They establish that coin is issued only at the settlement of an authenticated experience and that the ledger and conservation identities hold. No statement relates issuance to the allowance, which is why the proofs did not catch any of this.

## The design the model is meant to follow

- Ruling R16, as recorded in the header of the file (lines 63–64): "RUIPA is a per-DID, per-week schedule; max 3,000 per participant per experience; 6,000 debit per authenticated seat; hard forward locks; nothing carries across weeks".
- The October 2025 allocation design: a successful bid uses up twice its amount from the weekly allowance, one half going to the supply side and one half to the participant's Main account. A bid of 1,000 debits 2,000.
- The chief architect's statement of 29 November 2026: the weekly grant of 18,000 covers three live experiences when the maximum is used. A participant commits up to 6,000 on an experience and that is split equally. A commitment of 4,000 gives 2,000 to each side. Issuance of 36,000 from one week's allowance "is not what we have ever contemplated".

In the model's vocabulary `b.amount` is one half (at most `standardStake`, 3,000). In the design's vocabulary the "bid" is both halves (at most 6,000).

## 5a. A growth-auction bid uses up half of what it issues

**Where.**
- `lockRuipa` (lines 509–527) requires `b.amount ≤ standardStake` (line 517) and `ruipaUsed + b.amount ≤ weeklyAllowance` (line 518), and adds `b.amount` to `ruipaUsed` (line 525).
- `settleGrowth` for a RUIPA-funded bid (lines 624–654) increases `supply` by `2 * b.amount` (line 646) and records `b.amount` issued to the participant and `b.amount` to the supplier. It does not touch `ruipaUsed`.
- `releaseLock` (line 558) returns `b.amount` to the allowance.

**Consequence.** One week's allowance of 18,000 admits six locks at 3,000, or nine at 2,000. Each settles for twice its amount. Issuance of 36,000 follows from an allowance of 18,000, excluding the envelope. The design intends at most 18,000.

**Contrast.** `settleSeeding` (lines 601–622) is correct on this point: it uses up `twinnedDebit` (6,000) of allowance for each authenticated seat and issues `standardStake` (3,000) to the participant.

**Proposed replacement (recommended): lock both halves at the bid.**
- `lockRuipa`: guard `ruipaUsed + 2 * b.amount ≤ weeklyAllowance`; add `2 * b.amount` to `ruipaUsed`.
- `releaseLock`: return `2 * b.amount` for a RUIPA-funded lock.
- `settleGrowth`, `forfeit`: unchanged. Amounts issued are unchanged.

**Alternatives, not recommended.**
- Debit the second half at settlement, as `settleSeeding` does. The settlement could then fail for want of allowance the participant has since committed elsewhere, which defeats "hard forward locks".
- Redefine `b.amount` as both halves and issue `b.amount / 2` to each side. This introduces truncating division into the supply arithmetic.

**Expected effect on the proofs.** `ruipaUsed` does not appear in the invariant `Inv` (lines 1176–1181). The conservation and ledger proofs should be untouched. `RUIPA_nontransferable` and `far_bid_is_bonded` match on `lockRuipa` and need re-checking. This expectation is from reading, not from a build.

**Statements a contributor should kernel-check on the unchanged file** (untested as written):

```lean
-- the lock consumes exactly the bid
theorem strike5a_lock (s s' : State) (b : Bid) (hs : Step s (.lockRuipa b) s') :
    s'.ruipaUsed b.did b.week = s.ruipaUsed b.did b.week + b.amount

-- the settlement of a RUIPA-funded bid issues twice the bid, envelope aside
theorem strike5a_settle (s s' : State) (e : ExpId) (b : Bid) (sup : DID) (env : Envelope)
    (hs : Step s (.settleGrowth e b sup env) s') (hr : b.fromMain = false) :
    s'.supply = s.supply + 2 * b.amount + envTotal (env ++ contractEnv s b.amount)
```

## 5b. Nothing limits a participant to one bid on an experience

**Where.** `lockRuipa` and `bidMain` (lines 509–550) carry no guard that the bidder holds no existing lock on the same experience. `register` has such a guard for registrations (`hone`, line 491); the bid constructors do not. `settleGrowth` requires only that `b.did ∈ e.authenticatedDIDs`, so one recorded presence settles every lock that DID holds on the experience.

**Consequence.** A participant can take several seats on one experience, each within the per-bid cap, and receive issuance on each for a single attendance. R16's "max 3,000 per participant per experience" is enforced per bid, not per participant.

**Question for the chief architect.** Is one participant, one bid per experience the rule? If so, the proposed guard is: no lock in `s.locks` with the same `did` and `exp`. If a participant may hold several seats (for example for carried family members), the carrier model says each credential belongs to its own holder, which points to the same rule.

## 5c. Erasure and deactivation restore a full allowance

**Where.** `erase` (lines 402–406) and `deactivate` (lines 412–414) set `ruipaUsed := clearW s.ruipaUsed d`. `clearW` (lines 246–248) sets the DID's *used* allowance to zero for every week. `activate` (lines 408–410) requires only that the DID is verified, and erasure leaves `verified` unchanged (`T3_erasure`). Locks are not removed.

**Consequence.** `ruipaUsed` records allowance *used*, so clearing it to zero returns the whole allowance. A participant can lock a week's allowance, deactivate, activate, and lock it again, any number of times. The earlier locks remain and settle, because `settleGrowth` checks `active` only at settlement.

**Likely intent.** The read-back strike of 18 August says erasure "also deactivates and clears the schedule". The intent appears to be that the DID's allowance on the instance it leaves is forfeited, not replenished.

**Question for the chief architect, with two candidate rules.**
- (i) On erasure or deactivation the DID's allowance for the current and all future weeks is treated as fully used on that instance, and its RUIPA-funded locks are released.
- (ii) The schedule is left as it is; `active = false` already prevents new bids, and reactivation resumes where it left off.

(ii) is the smaller change and removes the reset. (i) matches the words "clears the schedule" more closely.

## 5d. A seeding settlement can be repeated for the same participant

**Where.** `settleSeeding` (lines 601–622) has no guard that the participant has not already been settled for the experience.

**Consequence.** While allowance remains, the same participant can be settled more than once for one attendance: up to three times in a week at 6,000 each, and without limit when combined with 5c.

**Question for the chief architect.** This looks like the release-once property that the RP1 checker carries in its release log (condition 4), which issue #5 is to compose into Model Zero. If so, 5d is closed by that composition and need only be recorded there. If Model Zero is to be safe on its own, a per-participant, per-experience settled marker is needed in `State`.

## A statement that would guard the bound

Whatever is ruled on 5a to 5d, the bound itself should be stated and proved, so that no later change can reopen it:

> In every reachable state, for every DID and every week, the coin issued at growth and seeding settlements on that DID's commitments for that week does not exceed the weekly allowance in force when those commitments were made.

Stating it needs care on three points: the allowance is a governance parameter that can change (`govParams`), so the bound must fix the value at lock time as D-F did for the bond; the envelope is issued separately and is outside this bound; and Main-funded locks issue nothing to the participant and must be excluded. Drafting the exact statement belongs in the brief.

## Related, not part of this strike

Envelope amounts are unconstrained in v0.2.1: `settleOrdinary`, `settleGrowth` and `settleSeeding` accept any envelope whose recipients are verified. Ruling D-Q partitions the supply side into lines for v0.3 (issue #4). It is noted here only because it is a second way issuance is not yet bounded.

## Rulings requested

1. **5a:** adopt "lock both halves at the bid" for growth-auction bids.
2. **5b:** one bid per participant per experience, or state the intended rule.
3. **5c:** rule (i) or (ii).
4. **5d:** closed by composing the checker's release log (issue #5), or a settled marker in Model Zero.
5. **The bound:** add the weekly-issuance statement to the brief for v0.3.

*Nothing has been awarded to this programme by any funder; nothing is payable by anyone unless it is.*
