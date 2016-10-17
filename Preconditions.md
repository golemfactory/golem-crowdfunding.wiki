# Params and variables

- S - funding start block
- E - funding end block (E ≥ S)
- M - funding cap in ETH
- R - token creation rate
- D - migration address

- b - current block
- t - current number of tokens (token supply)
- v - value sent
- e - endowment generated flag
- s - sender
- g - Golem Factory

# Functions

Function | Precondition 1 | Precondition 2 | Precondition 3
---------|----------------|----------------|---------------
transfer() | b > E or t ≥ RM
setMigrationAddress() | b > E or t ≥ RM | s = g | D = 0
migrate() | D ≠ 0
changeGolemFactoryAddress() | b ≥ E or t ≥ RM | s = g
genereateTokens() | b ≥ S | b ≤ E | Rv + t ≤ RM
genereateEndowment() | b > E or t ≥ RM | not e
withdrawFunds() | b > E or t ≥ RM