# Scenarios
1. No token is created during the crowdsale.
2. Min is not reached before crowsale ends. 
3. Min is reached, but max cap is not reached before crowsale ends. 
4. Max cap reached before crowsale ends. 

# Scenerio 1: No token created 

https://testnet.etherscan.io/address/0xc3981aca7926144d06ce90fffed2e2fa48a933fe

Before crowdfunding:

1. Check that it's not possible to send ether to the contract. 
    * https://testnet.etherscan.io/tx/0xc77332c3e4b7159657bf4c57f1110600499d76ca59ea7f8ba2141c7bfc9f22ad
    * https://testnet.etherscan.io/tx/0x3953013890cae5f433e202ddd147e405b2c70521daab9d6299510ee5c6ffc0d8

After crowdfunding: 

1. Check that running finalize function after contract end is not possible. 
    https://testnet.etherscan.io/tx/0xd329bf269932a82309559ffe83c1c036ed78c47a1798f4e5237e73699e4e06b2
2. Check that total ETH is equal to 0  - https://testnet.etherscan.io/address/0xc3981aca7926144d06ce90fffed2e2fa48a933fe
3. Check that total number of GNT is equal to 0. - Checked
4. Check that it's not possible to send ether to the contract
   * https://testnet.etherscan.io/tx/0x59c18350cd46b7cf9fc3e982e9c91a4e23c174d1449d96ff0304791ba49df72d

# Scenario 2: Min not reached - refund 

https://testnet.etherscan.io/address/0x8e762208d5251ac4a94f5920e8aee5eed8b62ff9

During crowdfunding: 

1. Send at least 4 transactions with small number of ETH from 3 different accounts when crowdfunding is active (one account sends ether twice). Total sum of ETH sent should be lower than crowdsale's min. 
   * Account with two transactions: https://testnet.etherscan.io/tx/0x1dd45a9a50d049a8b4b0640262dbc3542d6c4419cb696b52dbd028f4576f96b0
https://testnet.etherscan.io/tx/0xf3c02bf1b703cf1d877220fd3f7850a17fecddd7b11f78ac6af14f5c052f12f3
   * Dev account: 
https://testnet.etherscan.io/tx/0xe92d0f073d9bb0ebcc8ed4877121e5c1436aa5546603d15d704a99579fe97f6d
   * Additional: 
https://testnet.etherscan.io/tx/0x210d4963545974e0911d3629bd3916c15891b8a2ddfff07de3d9463438eeb2c0

2. Check that GNT balance for each address is as high as expected (1000 * amount of sent ETH) - Checked
3. Check that running finalize function is not possible. 
   * https://testnet.etherscan.io/tx/0x0e5cf0eb3e692f846b84d430e2d856422fc36680af56d0bd1207da251b6a517a

After crowdfunding: 

1. Check that running finalize function is not possible. 
    * https://testnet.etherscan.io/tx/0x9e82da5ee5dd60d26c67c73dbf3195418143efbd879b9073eecd3db638e98493
2. Check that GNT balance for each address is as high as expected (1000 * amount of sent ETH). - Checked
3. Check that amount of  ETH in the contract is equal to ETH send with all tranactions. - Checked 
4. Check that total number of created GNT tokens is equal to the sum of all nodes balances. - Checked
5. Run refund function for each address that took part in the crowdfunding. 
6. Check that each node return back the amount of ETH that it has sent. - Checked
7. Check that GNT balance for each address is equal to 0. - Checked
8. Check that total number of GNT created is equal to 0. - Checked

# Scenario 3: Min reached, max not reached

https://testnet.etherscan.io/address/0xcfa0a824b560de7edad64f021c8028df50cb1293

During crowdfunding: 

1. Send at least 4 transactions with small number of ETH from 3 different accounts when crowdfunding is active (one account sends ether twice). Total sum of ETH sent should be higher than crowdsale's min, but lower than crowdsale's max. One of the accounts should be also a developer account.
   * Account with two transactions: 
https://testnet.etherscan.io/tx/0x3519a2129de99dbc268528ab63abc66cc98587ac683620a92ebefb73e08452df
https://testnet.etherscan.io/tx/0x58eae85382471502e50078515e9890a73f9e3407785070c22d8a0c4d397dabac
   * Dev account: 
https://testnet.etherscan.io/tx/0x066f3508e138c2bb59ce0c958996ffbee27bc82a4c1755ebb96725214a079be0
   * Additional: https://testnet.etherscan.io/tx/0x066f3508e138c2bb59ce0c958996ffbee27bc82a4c1755ebb96725214a079be0
2. Check that GNT balance for each address is as high as expected (1000 * amount of sent ETH). - Checked
3. Check that running finalize function is not possible. 
   * https://testnet.etherscan.io/tx/0xd4adb125afcdcaa51dd520d68b214dd13542217a906ff39807081396532fc915

After crowdfunding: 

1. Check that GNT balance for each address is as high as expected (1000 * amount of sent ETH). - Checked
2. Check that amount of  ETH in the contract is equal to ETH send with 4 tranactions. - Checked
3. Check that total number of created GNT tokens is equal to the sum of 3 nodes balances. - Checked
4. Check that it is not possible to run refund function for any node. 
   * https://testnet.etherscan.io/tx/0x89259ec16a4da58bce823360e5dcaa83b92cc1723787134af9bbb38c6dc2b11c
   * https://testnet.etherscan.io/tx/0x859d8dd87949d491e83c970b9348197b4901e3c047849357579072a9007380d6
   * https://testnet.etherscan.io/tx/0x68accbd634576f46b3644c10ceafae399b5fb8894dd9be5696df85f7c215d5a9
5. Run the finalize function from GolemFactory node
   * https://testnet.etherscan.io/tx/0xad9e1325322992cb90bb3d9b790f8e40a292e7831313e3e82c53f2a71214ce3d
6. Check that the number of total GNT token has increased, so old GNT= 82% * new GNT. - Checked
7. Check that the number of tokens for developers is equal to 6% of total GNT. - Checked
8. Check that the number of tokens for GolemFactory is equal to 12% of total GNT. - Checked
9. Check that token balance for each developer is as high as expected. - Checked
10. Check that other users balances where not changed. - Checked
11. Check that whole contract ETH has been send to GolemFactory. - Checked 
12. Check that it's not possible to run finalize. 
    * https://testnet.etherscan.io/tx/0x3a188c8b5385962e2a23723fc20357be1fb0469df3ee377df322940434820251
13. Check that it's not possible to run refund. 
    * https://testnet.etherscan.io/tx/0xc6492b8d096343202e459443311713a94038b5690462e6879392db95fb114a89
    * https://testnet.etherscan.io/tx/0x9baa50b323a038df608445aebc91eff4a8b9f2b17e0ae77eeed69e9952abab88
14. Check that the crowdfunding is not active. - Checked

# Scenario 4: Max reached 

https://testnet.etherscan.io/address/0xec5a3af71163798e7ab6cd2987fca2734d0bab80

During crowdfunding: 

1. Send at least 4 transactions with small number of ETH from 3 different accounts when crowdfunding is active (one account sends ether twice). Total sum of ETH sent should be lower then crowdsale's max. One of the accounts should be also a developer account.
  * Account with two transactions: 
https://testnet.etherscan.io/address/0xf7597ec9c5b6abc0d0decf176f66726db3f5a4dc
https://testnet.etherscan.io/tx/0x4af9007cd1e3947d19010cc119e2ef0bebd0e4ca43457c9a2ed28590dcc4384b
   * Dev account: 
https://testnet.etherscan.io/tx/0x4af9007cd1e3947d19010cc119e2ef0bebd0e4ca43457c9a2ed28590dcc4384b
   * Additional:
https://testnet.etherscan.io/tx/0x3b8045bf9c8ba803016107154d6d551ca9fc807a6b2d9bac0abdacd273ba84f0
2. Check that it's not possible to send a transaction that would create more GNT tokens than max.
https://testnet.etherscan.io/tx/0x7701c6a511462cb3c019a28288be1c3d7d8255cd831bb154be6142e0a5643b9a
3. Check that GNT balance for each address is as high as expected (1000 * amount of sent ETH). - Checked
4. Check that it's not possible to send more ETH to the contract. 
https://testnet.etherscan.io/tx/0x33f84cd0902cd2ccd1a347e448148a7bf14043337f01cdd2c217e5a22fe3c1a8
5. Repeat "after crowdfunding" steps (1-14) from scenario 3.  - Checked


# Migration

Checking migration:

Token: https://testnet.etherscan.io/address/0x1ba8acbbf612dbe521b7304cfdd0506a8c50ee76
Target token: https://testnet.etherscan.io/address/0xa20CE0bf4Acf398aF9B9b3AE41b942c8761b9eA6
Migration agent: https://testnet.etherscan.io/address/0x50A79FCc4184E94eDf6F2f8E28189717EfD753c0

1. Check that it's possible to run migration.  - Checked
2. Set migration agent from GolemFactory account (example migration contract should be used)
    * https://testnet.etherscan.io/tx/0x43f3adeb2576ecc7de373f93437bc136bb983c6f35e3851b722e8ff7c7605857
3. Run migrate function for some nodes that have non-zero balance.  
    * https://testnet.etherscan.io/tx/0x03418208e8ad7e6fc9a1113394ea74efedf6b2f25cdc2fc5b184332011c35d20
    * https://testnet.etherscan.io/tx/0xbe954562d8bc95c4b42ce94060d4b786003b289feffef6e0140b0414deb3e294
    * https://testnet.etherscan.io/tx/0x77d6bb1ca3f261cc3b3f564c49b5761568ae1603082272f2f5359765f22ae246
    * https://testnet.etherscan.io/tx/0xb18d89f80df42a82f8aaaedc636c254dd2d04727bda6f845ae8ff0eb652db88e
4. Check that total migrate amount is equal to previous GNT amount. - Checked
