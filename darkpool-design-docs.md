# Darkpool

## Matching Engine

The matching engine is the main componenet of darkpool. It manages buy and sell orders from clients to facilitate trades. The matching engine keeps a list of buy and sell orders in its order books and matches them with market order, limit order and stop order rules. After matching the orders, it records the trade in the ledger and informs the clients.

### Order