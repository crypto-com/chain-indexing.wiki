## Aggregates


## Commands
`Command` is:

- A request (imperative sentence)
- May fail
- May affect multiple Aggregates

For example: `Index Block`, `Run Cron Job`

### CMD1 - Index Block


## Events

- Statement of facts that happened (past tense).
- Never fails.
- May affect a single Aggregates.

For examples: `Block Indexed`, `Current Block Tx Collected`

### 


## Reference

- [Aggregates & Commands from resolve-hacker-news](https://github.com/reimagined/resolve/tree/master/examples/hacker-news/common/aggregates)
- [Events from resolve-hacker-news](https://github.com/reimagined/resolve/blob/master/examples/hacker-news/common/event-types.js)
