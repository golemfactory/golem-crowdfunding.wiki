1. No token is created during the crowdsale 
    1. Try to send ether to the contract before crowdsale begins.
        1. Transaction should fail, no token should be created, no ETH should be transfered to the contract. 
    2. Try to send ether to the contract after crowdsale ends. 
        1. Transaction should fail, no token should be created, no ETH should be transfered to the contract. 
    3. Check that running finalize function after contract ends is not possible. 
2. Min is not reached before crowsale ends. 
    1. Send 4 transactions with small number of ETH from 3 different accounts when crowdfunding is active (one account sends ether twice). Total sum of ETH sended should be lower than crowdsale's min. 
         1. GNT balance for each address should be as high as expected. For account that has sended ETH twice it should be 
            equal to the sum of bought tokens, total amount of tokens in contract should be equal the sum of accounts            balances, total amount of ETH in the contract should be equal to the sum of sended ETH. 
    2. Check that running finalize function after contract ends is not possible. 
    2. After contract ends, call refund function for each account.
         1. For each account the balance after refund should be equal to 0, total amount of ETH after refund should be equal to 0, total number of GNT after refund should be equal to 0. 
3. Min is reached, but max cap is not reached before crowsale ends. 
4. Max cap reached before crowsale ends. 
