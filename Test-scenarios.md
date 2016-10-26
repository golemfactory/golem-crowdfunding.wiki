1. No token is created during the crowdsale 
    1. Try to send ether to the contract before crowdsale begins.
        1. Transaction should fail, no token should be created, no ETH should be transfered to the contract. 
    2. Try to send ether to the contract after crowdsale ends. 
        1. Transaction should fail, no token should be created, no ETH should be transfered to the contract. 
    3. Check that running finalize function after contract ends is not possible. 
2. Min is not reached before crowsale ends. 
    1. Send a few transactions with small number of ETH (with a total sum lower than crowdale's min) after crowdsale begins.

 
3. Min is reached, but max cap is not reached before crowsale ends. 
4. Max cap reached before crowsale ends. 
