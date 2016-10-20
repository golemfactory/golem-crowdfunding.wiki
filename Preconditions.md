# Params and variables

- Start - funding start block
- End - funding end block (E ≥ S)
- Max - funding cap in tokens
- Min - funding min in tokens

- b - current block
- t - current number of tokens (token supply)
- v - value sent
- e - endowment generated flag
- s - sender
- g - Golem Factory
- f - funding mode flag
- d - migration address

# Atomic states

1. Funding `f`
   1. Before `b < Start`
   2. Active `b ≥ Start and b ≤ End and t < Max`
   3. Finished `b > End or t ≥ Max`
      1. Failure `t < Min`
      2. Success `t ≥ Min`
2. Operational `not f`
   1. Normal `not d`
   2. Migration `d`

# Functions

- create(): Active -> (Active, Success)
- refund(): Failure
- finalize(): Success -> Normal
- transfer(): Operational
- startMigration(): Normal -> Migration
- migrate(): Migration
- takeFunds(): Operational


# ~~Functions~~

This is outdated approach.

Function | Precondition 1 | Precondition 2 | Precondition 3
---------|----------------|----------------|---------------
transfer() | b > E or t ≥ RM
setMigrationAddress() | b > E or t ≥ RM | s = g | D = 0
migrate() | D ≠ 0
changeGolemFactoryAddress() | b > E or t ≥ RM | s = g
genereateTokens() | b ≥ S | b ≤ E | Rv + t ≤ RM
genereateEndowment() | b > E or t ≥ RM | not e
withdrawFunds() | b > E or t ≥ RM