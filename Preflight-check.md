Deployment
----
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
11. deploy bridge UI 
12. deploy monitoring

Checks
----
13. run test tx from home to foreign
14. run test tx from foreign to home
15. increase home daily limit
16. increase foreign daily limit
17. add validator on home and foreign
18. stop the bridge operations by changing the limits, make sure that the bridge does not relay transactions
19. accidentally send POA20 to foreign address and use claimTokens to withdraw from it
20. stop all bridges and make sure monitoring works
21. change contract addresses and make sure monitoring works
22. roll back local dbs on validators and make sure they don't do double spend
23. make malicious validator's tx and make sure monitoring works on home
24. make malicious validator's tx on foreign and make sure monitoring works
25. spend all money on validator account and check monitoring
26. try to deposit more than max deposit value
27. try to deposit less than min deposit value
28. try to withdraw more than max withdraw value
28. try to withdraw less than min withdraw value
27. hit daily limit
28. verify it waits for 8 blocks before sending tx
29. upgrade bridge contracts to new version and make sure that balances of POA and POA20 was not changed, the bridge can still withdraw and deposit (withdraw first), rollback of dbs will not lead to double spend 
