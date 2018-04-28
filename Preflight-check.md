1. Prepare Multisig contracts for Home and Foreign
2. Choose number of validators (3 for example). Gather ETH public keys.
3. Fund with POA and ETH all 3 keys. Try small amounts first. (max 1 eth, 1 poa)
3. Choose required signatures threshold (2 for example)
4. Fund temporary deployment account from which all contracts will be deployed.
5. git clone poa-bridges contracts; npm install; npm run compile
6. cd deploy && npm install
7. prepare .env file with correct RPC URLs, Validators eth addresses, Max, Min, Daily thresholds
8. run node deploy.js
9. Update https://medium.com/@poanetwork/ medium post with official contract address