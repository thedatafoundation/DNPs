---
number: '00012'
title: Validator Set Reduction for Maintenance Mode
authors: TBD
sponsors: TBD
created: 2026-12-09
type: Standard
status: Draft
supersedes:
superseded-by:
extends: '00011'
---

## Summary

DNP-00012 reduces the DATA Network active validator set from 21 to
**7** validators. The network runs in maintenance mode until it
migrates to Sui. A smaller set lowers operating cost and makes
coordination for the remaining upgrades simpler.

The change takes effect at a hard fork. At the fork block, the **7**
validators with the most stake stay in the set. All other validators
leave the set and move to unbonding status automatically. Their
delegations stay until delegators move or unstake them.

Community discussion: [forum post](https://forum.datafdn.org/) (link
to be added after the forum post is published).

## Motivation

The DATA Network L1 will shut down after the migration. Until then,
the network must stay secure and process transactions, but it does
not need to grow.

The network still needs upgrades before shutdown: the issuance change
(DNP-00013) and the shutdown itself. Fewer operators make each upgrade
faster and easier to coordinate while eliminating unnecessary
maintenance costs.

## Proposal

The key words "MUST", "REQUIRED", ... in DNP documents are to be
interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt)
and [RFC 8174](https://www.ietf.org/rfc/rfc8174.txt).

### 1. New Set Size

Set the staking parameter `max_validators` from 21 to **7**.

### 2. Activation

The change activates in the v1.9.0 hard fork (Frontinus upgrade):

- **Aeneid testnet:** block 28080000, estimated Wed, Dec 23, 2026
- **Mainnet:** block 26488000, estimated Mon, Jan 4, 2027, 13:44 UTC

The block height triggers the fork. The dates are estimates and can
move if the average block time changes.

At the fork block, all nodes stop at the same height. Each node then
restarts on v1.9.0 and continues from that block. Block production
resumes when validators with more than 2/3 of the voting power run
v1.9.0. The pause is short when operators use cosmovisor. No
transactions or balances are lost.

### 3. Who Stays

The chain ranks validators by total stake at the fork block. The top
**7** stay. There is no manual list. Stake can still move before the
fork, so the final set is known only at the fork block.

### 4. Upgrade Steps for Node Operators

1. **Before the fork block, upgrade to v1.8.2.** v1.8.2 does not
   change state. It only stops the node at the fork block. Mainnet
   nodes on v1.8.0 can upgrade directly to v1.8.2.
2. **Prepare v1.9.0.** If you use cosmovisor, install the v1.9.0
   binary for this upgrade as the release notes describe. Cosmovisor
   then switches the binary at the fork block.
3. **At the fork block, the node stops.** If you do not use
   cosmovisor, replace the binary with v1.9.0 and restart the node.

Validators with more than 2/3 of the voting power MUST run v1.8.2
before the fork block. If they do not, the network can stop at the
fork block until enough validators upgrade.

A node that is not on v1.8.2 does not stop at the fork block. It
stops following the network and must be resynced or restored from a
snapshot.

### 5. What Happens at the Fork

The network keeps its existing staking rules and only lowers the
number of seats.

1. **At the fork block**, the chain sets the maximum number of
   validators to 7. It does this in the same block, before it updates
   the validator set.
2. **In the same block**, the chain sorts validators by stake. The top
   **7** keep signing blocks. The others stop signing blocks from the
   second block after the fork block.
3. **Removed validators start to unbond.** They earn no new rewards
   from the fork block. After 14 days (the unbonding period), their
   status changes to unbonded.
4. **No slashing.** Leaving the set because of this change is not a
   fault. No validator or delegator loses stake because of it.
5. **The set stays open.** A removed validator can come back if its
   stake becomes larger than the smallest validator in the set. This
   is the same rule that applies today.

The v1.9.0 code applies the new value with a check that can only
lower the set size. It changes no other staking parameter for this
DNP.

### 6. What Happens to Delegators

Delegations to a removed validator are not closed or returned
automatically. The stake stays delegated to that validator.

- **Principal:** stays delegated. It is not slashed and not returned
  automatically.
- **Rewards earned before the fork:** not lost. They are paid out as
  usual.
- **New rewards:** none from the fork block, while the validator is
  outside the set.
- **Redelegate to a validator in the set:** allowed at any time. The
  stake starts to earn at the new validator at once. The move
  completes when the old validator finishes its 14-day unbonding.
  After 14 days it completes at once.
- **Unstake:** allowed at any time. Tokens return after the normal
  14-day unbonding period.
- **Locked tokens:** can move only to a validator in the set that
  accepts locked tokens.

Notes for delegators:

- Redelegated stake cannot redelegate again until the first move
  completes.
- If you are the only delegator of a validator that left the set more
  than 14 days ago, leave at least 1,024 DATA when you redelegate.
- Stake at a removed validator stays subject to slashing for faults
  that occurred before it left the set, until unbonding ends. This is
  standard behavior.

### Drawbacks

- **Lower fault tolerance.** A BFT network of N validators stops if
  more than one third of the voting power fails. Assuming equal stake
  distribution, 21 validators tolerate 6 failures. 7 validators
  tolerate 2. 5 validators tolerate 1.
- **More concentration.** Fewer operators hold all voting power, and
  the DATA Foundation operates a part of the set. The network becomes
  more dependent on a small group of operators. This is acceptable
  only for a network in maintenance mode that will shut down.
- **Delegators must act.** Delegators of removed validators earn
  nothing until they redelegate or unstake. Some delegators will not
  see the notice in time.
- **Removed operators lose income.** Their commission stops at the
  fork block.
- **The set can change after the fork.** A large stake move can push
  a validator in or out of the set. The Foundation will keep enough
  distance between the last validator in the set and the first
  validator outside it.

### Alternatives Considered

<!-- DRAFT: not in the Notion source. The authors must confirm or
replace this section before the PR leaves draft. -->

- **Keep 21 validators.** This keeps fault tolerance, but the network
  pays for 21 operators while it only needs to stay live until
  shutdown.
- **A set between 5 and 8.** The authors considered this range. 7
  tolerates one more failure than 5 (with equal stake) and keeps
  coordination simple.
- **Shut down without a reduction.** The issuance change (DNP-00013)
  and the shutdown still need upgrades. A smaller set makes those
  upgrades easier to coordinate.

### User Impact

- **Delegators of validators that stay:** no change.
- **Delegators of removed validators:** stake is safe, but it earns
  nothing until they redelegate or unstake. See "What Happens to
  Delegators".
- **Validators that stay:** upgrade to v1.8.2 before the fork block,
  then run v1.9.0 from the fork block. See "Upgrade Steps for Node
  Operators". Each keeps a larger share of the stake and of the
  rewards.
- **Removed validators:** stop signing at the fork block and unbond
  over 14 days. They can shut down their nodes after the fork. Their
  delegators should be told before the fork.
- **Non-staking holders:** no direct change.

## Prior Art

- **DATA Network (DNP-00011):** 80 → 21. Smaller set, deferred at an
  upgrade height. Done (Seneca upgrade).
- **Stargaze:** → 15. Simpler coordination and upgrades for chain
  sunset and migration. Proposed as a separate binding vote in the
  2026 wind-down.
- **dYdX Chain:** 60 → 31, then 31 → 21 proposed. Lower fee revenue
  while validator costs stay fixed; easier coordination. 31 done in
  March 2026; 21 submitted as proposal 396 (Sept 2026).
- **Osmosis:** 120 → 100 → 70; 70 → 30 discussed. Operating cost and
  efficiency. 100 and 70 done (props 976, 1017).
- **Polkadot:** 600 → 500 → 400 → 320. Efficiency. Planned before end
  of 2026.
- **Cosmos Hub:** 180 → 100. Performance for institutional products.
  Draft, paused.
- **Regen Network:** 75 → 21. Many validators run at a loss. RFC.

Stargaze is the closest case. It reduced its set as one step of a
planned shutdown and migration, as a separate vote from the token and
migration steps. DNP-00012 follows the same order: reduce the set
first, then change issuance (DNP-00013), then shut down.

References:

- [Stargaze wind-down (pleb.is)](https://pleb.is/how-to-end-a-blockchain-what-stargaze-gets-right/)
  · [Stargaze on Plebis](https://pleb.is/gov/community/stargaze)
- [dYdX: Reduce Active Set to 21](https://dydx.forum/t/drc-reduce-active-set-to-21/5153)
  · [dYdX: Reduce to 50](https://dydx.forum/t/drc-reduce-active-validator-set-to-50/3605)
  · [dYdX: 60 → 30](https://dydx.forum/t/analysis-and-proposals-on-dydx-chain-and-dydx-tokenomics-reduce-the-active-set-from-60-to-30-validators/3138)
- [Osmosis: Reduce Validator Set to 30](https://forum.osmosis.zone/t/reduce-validator-set-to-30/4146)
- [Polkadot: cut to 320 (TokenPost)](https://www.tokenpost.com/news/technology/49054)
- [Cosmos Hub: 180 → 100 draft](https://forum.cosmos.network/t/paused-draft-reduce-the-cosmos-hub-active-validator-set-from-180-to-100/17153)
- [Regen: reduce to 21](https://forum.regen.network/t/rfc-proposal-draft-to-reduce-active-validator-set-to-21-validators/59)
