---
number: '00013'
title: Staking Rewards Upgrade
authors: PIP Labs
sponsors: Ramarti (Raul Martinez)
created: 2026-11-23
type: Standard
status: Draft
supersedes:
superseded-by:
extends:
---

## Summary

DNP-00013 updates DATA's staking reward structure to support the network's DePIN
data-supply strategy. Collection partners and physical AI capture hardware
produce real-world datasets for AI labs; revenue from data-supply contracts
supports continued collection and regular revenue-funded DATA buybacks. Cubic
reward weighting is intended to encourage participants to build and maintain
meaningful staked positions.

The upgrade combines cubic weighting with a temporary increase in staking
issuance, subject to a combined additional cap of 373,189,174 DATA. The DATA
Foundation will direct a share of staking rewards it receives to verified data
collection and capture infrastructure. This links the reward upgrade to the
development of a commercial data-supply network; the Foundation's allocation and
buyback policy are set out below.

Activate at block 26488000, expected around 4 January 2027, 13:44 UTC, together
with the DNP-00012 validator set reduction, once governance approval and
technical readiness are confirmed, targeting January 1 - 15, 2027. Restore the
existing base rate when the additional budget is exhausted or at 00:00 UTC on 1
January 2028, whichever comes first. Cubic weighting remains in effect. This
proposal introduces no additional holding-period tiers or voluntary time-lock
requirements.

## Motivation

### Funding Data Supply

AI models have been trained largely on data gathered from the public internet.
That source is close to exhausted for the next stage of development, and
physical AI needs data the internet never held: real-world capture from cameras,
sensors and touch, collected with contributor consent. This data has to be
produced, and producing it has an upfront cost.

Buyers commit to large purchases once a network can deliver the volume and
quality they specify. Contributors and device operators incur collection costs
before there is enough saleable data to cover those costs. Token rewards can
help fund that early supply, allowing a distributed physical infrastructure
network, or DePIN, to build capacity ahead of commercial demand.

DNP-00013 supports this development period for the DATA Network. The DATA
Foundation will direct a share of the staking rewards it receives to a reward
pool for verified captures registered on Trace. That pool will help pay
collection partners and their contributor apps, including Numo with 150,000
registered users, and support capture hardware such as stereo cameras and
tactile gloves. Funding is limited to rewards actually allocated to the pool,
with the aim of making collection increasingly supported by commercial revenue.

### Physical AI Hardware and DePIN

DATA has entered into a strategic relationship with a physical AI data capture
hardware company through an ecosystem partner. This relationship expands access
to stereo cameras and tactile capture hardware for collecting the real-world
data AI models need.

The DePIN model connects this hardware with collection partners, contributors
and device operators. Contributors capture physical-world data, register
verified captures on Trace and receive DATA rewards under the reward pool's
eligibility rules. Hardware access, contributor incentives and data provenance
together support a supply network that can grow as commercial demand develops.

### AI Lab Contracts and Revenue-Funded Buybacks

Commercial data-supply contracts with AI labs connect this collection network to
paying customers. Delivering the volume and quality required by those contracts
turns verified captures into commercial data products. Revenue received from
fulfilled contracts can support continued collection and reduce reliance on
token-funded incentives.

The DATA Foundation will allocate a disclosed share of realized data revenue to
regular open-market DATA buybacks. The allocation and execution cadence will be
published before the buyback program begins. This connects commercial activity
to recurring token purchases while keeping the amounts tied to revenue actually
received. Buybacks do not automatically burn tokens or offset the new issuance
authorized by this proposal.

### Staking Participation

Cubic weighting strengthens the incentive to build and keep a meaningful stake
in the network. Reward weight grows with the cube of an address's total eligible
stake, so doubling that stake increases its weight eightfold, however it is
split across validators. The actual reward share still depends on the total
weight of all eligible positions. Withdrawing stake reduces weight and the share
of subsequent rewards, which creates an opportunity cost to exiting.

Participants may acquire tokens, stake existing holdings or consolidate
positions. The proposal does not assume that greater stake represents new
purchases, and it does not guarantee buying pressure, price appreciation or a
fixed staking yield.

Because position size drives rewards, DNP-00013 adds no duration bonus and sets
all lock-period and locked-token multipliers to 1.0. The network is expected to
migrate in 2027, so the proposal does not reward long staking commitments on the
current chain.

DNP-00009 reduced locked weight on the expectation that locked tokens would soon
unlock. The vesting schedule has since been extended, so that premise no longer
holds. Locked stake already carries full voting power, and treating it the same
for rewards lets each address's locked and unlocked stake be combined into one
position. The change affects only how rewards are shared and leaves total
issuance unchanged.

## Proposal

### 1. Issuance Parameters and Supply Impact

From the published activation block, staking issuance increases temporarily,
subject to a fixed additional budget of 373,189,174 DATA. The higher rate
replaces the existing rate and is not added to it. Issuance returns to the
existing base rate of 1.16552511 DATA per block when the additional budget is
exhausted, and in all cases by 00:00 UTC on 1 January 2028.

The additional budget runs from activation until 00:00 UTC on 1 January 2028.
For activation at block 26488000 (4 January 2027), modeled 2027 issuance
including base rewards is approximately 389 million DATA, or about 37.5% of
projected opening 2027 total supply. These figures describe supply inflation and
should not be read as staking yield. New issuance increases total supply and
dilutes holders whose reward receipts do not offset that increase.

The activation block, UTC timestamp, refreshed supply baseline and resulting
calendar-year estimates will be published before activation. The token cap
governs, and a change in the supply baseline does not authorize additional
tokens.

Additional issuance is released gradually and enforced against a per-block
ceiling, a time-based release limit and the cumulative budget. No rewards accrue
before activation, and there is no catch-up rate or carry-forward beyond the
deadline. Tokens already minted remain in supply after the return to the base
rate. The release formula and per-block parameters are set out in the Technical
appendix.

### 2. Cubic Reward Allocation

Replace linear staking weight with w = S³, where S is an address's total staked
balance across all validators and both token types (locked and unlocked),
measured in whole DATA. Each position weighs p × S², where p is the position's
balance, so the positions of one address always sum to S³. All rewards
multipliers are 1.000 for every staking period and for both locked and unlocked
validators. The staking periods and their lock durations stay.

Rewards go to active validators in proportion to the total weight of the
positions they hold. Each position receives its share of its validator's
rewards, after validator commission and protocol deductions. Stake on validators
outside the active set counts toward S but earns no rewards. Accounting,
rounding and payout rules are set out in the Technical appendix.

Cubic weighting changes reward allocation only. It does not itself change
consensus voting power, validator eligibility, existing unbonding rules or
principal vesting. Cubic weighting continues after the temporary issuance
increase ends unless governance separately changes it.

### 3. Supply Safeguards

The 373,189,174 DATA cap is the maximum additional issuance authorized by this
proposal. Supply modeling includes existing-rate rewards and the delayed vesting
schedule, and takes no credit for burns or buybacks.

Extra issuance is limited by block time, a per-block ceiling, a linear release
schedule and a cumulative cap. If actual supply, block production or scheduled
releases diverge from the model, an additional network upgrade must be made to
fix the issue. Stale or unreliable inputs do not authorize additional issuance.
Monthly figures and model assumptions are set out in the Technical appendix.

### 4. Data Collection Funding and Revenue-Funded Buybacks

The DATA Foundation will direct a share of staking rewards it actually receives
to a reward pool supporting verified captures on Trace, collection partners,
contributor payments, data quality review and physical AI capture hardware.
Before distributions begin, publish the allocation share, receiving addresses,
eligibility criteria, deductions and payment rules. Network-wide staking
issuance is distributed across eligible stakers; only rewards received and
allocated by participating entities are available to this pool.

Other stakers retain their rewards unless they opt into a separately disclosed
contribution arrangement. This proposal does not allocate 100% of Foundation
rewards to the pool or guarantee a fixed contributor budget. The operating plan
must match commitments to funds available. Undisbursed rewards already minted
remain included in the supply model.

The Foundation will fund regular open-market DATA buybacks from a disclosed
share of realized commercial data revenue, including revenue received under
data-supply contracts with AI labs. Publish the allocation policy and execution
cadence before the program begins, and make executed purchases verifiable.
Contract headline values, unsigned opportunities and unpaid invoices are not
available buyback funds. No buyback amount or token-price outcome is guaranteed.
Buybacks are not credited as an offset in the issuance or circulating-supply
model; any burn would require a separately disclosed policy.

DNP-00013 activates at the same fork height as DNP-00012, which reduces the
active validator set to 7. This proposal does not itself change the active
validator set or create an unfunded operating-cost guarantee. Disclose
commission effects and any proposed validator support, including its funding
source.

### 5. Implementation and Automatic Transition

Before activation, publish the activation block and UTC timestamp, reward
accounting rules, release-budget formula and supply data sources. Reconcile
current supply and scheduled releases. Test cubic allocation, per-address
aggregation across validators, rounding, faster-block scenarios, budget
exhaustion and the automatic return to base emissions.

The implementation must make reward parameters, actual minting and any
reductions verifiable. Activation occurs once governance approval and technical
readiness permit, with an anticipated window of 1 - 15 January, 2027 and no
backdated rewards. If readiness or supply data is insufficient, activation
waits. A later launch does not extend the 1 January 2028 deadline. Any extension
requires a new governance decision and updated supply analysis.

### Drawbacks and User Impact

Cubic weighting strongly favors concentrated positions and may encourage pooling
or consolidation. Splitting a balance across addresses reduces its aggregate
cubic weight. Splitting it across validators or token types from the same
address does not. Small positions can receive a lower share of rewards, so
simulations must show outcomes across position sizes.

Stakers' returns remain variable because they depend on total staking weight,
commission and the reward pool. No holding-duration bonus is created.
Non-staking holders experience material dilution if they receive no new tokens,
before burns or other supply changes. Additional dilution begins when the fork
settles; the actual calendar-year percentages depend on the activation timestamp
and actual issuance.

Collection partners receive funding only when participating entities actually
allocate rewards. Greater rewards do not establish commercial demand or
guarantee that data revenue will replace incentives. The automatic transition
limits the duration of additional minting, not the permanence of dilution or the
market impact of tokens already issued.
