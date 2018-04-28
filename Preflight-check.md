1. Prepare Multisig contracts for Home and Foreign
2. Choose number of validators (3 for example). Gather ETH public keys.
3. Fund with POA and ETH all 3 keys. Try small amounts first. (max 1 eth, 1 poa)
3. Choose required signatures threshold (2 for example)
4. Fund temporary deployment account from which all contracts will be deployed.
5. git clone poa-bridges contracts; npm install; npm run compile
6. cd deploy && npm install
7. prepare .env file with correct RPC URLs, Validators eth addresses, Max, Min, Daily thresholds
8. run node deploy.js
9. Update https://medium.com/poa-network/introducing-poa-bridge-and-poa20-55d8b78058ac medium post with official contract address
10. deploy all validator's nodes using Mr. X scripts
11. deploy monitoring
12. run test tx from home to foreign
13. run test tx from foreign to home
14. increase home daily limit
15. increase foreign daily limit
16. add validator on home and foreign
17. stop the bridge
18. accidentally send POA20 to foreign address and use claimTokens to withdraw from it
19. stop all bridges and make sure monitoring works
20. change contract addresses and make sure monitoring works
21. roll back local dbs on validators and make sure they don't do double spend
22. make malicious validator's tx and make sure monitoring works on home
23. make malicious validator's tx on foreign and make sure monitoring works
24. spend all money on validator account and check monitoring
25. stop gasprice oracle and make sure it falls back on static gasPrice
26. hit daily limit


