Main functions to cover:

## Auth

### Signup

### Login

----

## Interacting w/ markets

### rpc('get_predictions')
Get all questions the auth'd user has created or participated in.

### rpc('get_question', { username, qid })
Lookup a questions current state.

### rpc('get_transactions', ( username, qid })
Lookup an anonymized view of a question's transaction history.

### rpc('buy', { qid, usd, is_yes, expected })
Purchase a position.

### rpc('resolve_market', { qid, resolution })
A question creator can resolve a market to 'YES' | 'NO' | 'NEITHER'.

----

## Balance:

### Get user's current balance

### Get user's deposit address

### Get `last_deposit_check` timestamp