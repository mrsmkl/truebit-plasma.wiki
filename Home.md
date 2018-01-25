# Child chain that can have subchains

Will basically have implementations of the following contracts:
* File system
* Truebit task contract
* Interactive proofs
* Judge contract (no transaction types needed, called from verification game)
* Plasma child chain manager (same as the current contract, but there can be several subchains)

Some of the public methods do not have to be their own transaction types, but at least the
following are needed:
* Add IPFS file (if the file data is added, the blocks would have to include all data from child chains)
* Add code file, can be a part of the block. This will be the task associated with subchain. Part of the subchain creation?
* Owner of subchain submits a block (perhaps only this is needed, and no file stuff?)
* Transaction to a subchain
* Starting and challenging exits
* Exits are processed automatically if they are not challenged successfully
* Perhaps the owner of subchain posts the solution also
* Challenging the new state. Starts verification game
* Transactions needed for verification game

To calculate balances, the task will need all child chain balances as input. The task just has to check that these balances match with subchain balance hashes in the chain.
