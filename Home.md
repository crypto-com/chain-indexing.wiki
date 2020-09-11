Welcome to the chain index service wiki! You will find an overview of the project, research and discussions, and the details of the design decision behind.

Chain index service indexes the [Crypto.com Chain](http://chain.crypto.com/) states into the database for fast local retrieval. It highly facilitates the process of end-user applications, such as wallets and explorers, getting the historical and latest data from the chain.

## Project structure

[The clean architecture](https://github.com/mattia-battiston/clean-architecture-example)

## Event sourcing & CQRS

**What is event sourcing & why needs it?**

Event sourcing is a software architecture pattern which ensures that all changes to the application state are stored as a sequence of events. Comparing with CRUD, event sourcing can preserve the whole past states while CRUD is always storing and patching to the latest states. Therefore, we can not just query these events, but also use the events to reconstruct past states, and as a foundation to automatically adjust the state to cope with retroactive changes.

The main reasons that event sourcing pattern will benefit the chain index service a lot are,

- Blockchain data is naturally a sequence of events, such as block data with incremental block height, transactions inside the blocks, etc.
- Index service is a typical application that has lots of readers and a few writers, the event sourcing pattern can provide excellent horizontal scalability such as deliver a cluster of read-only databases or in-memory caches to serve flooding reading requests.
- Since all events are preserved, by creating database views based on the events, it can provide a much more flexible data model for new data fields (E.g. as calculating the `uptime` for a validator based on historical data).
- No more migration scripts and re-index from the genesis block, as long as the events are defined properly and completely.

**How about CQRS?**

CQRS(Command Query Responsibility Segregation) is actually the pattern that makes event sourcing possible, it separates reading and writing into two different groups as `Query` and `Command`. [The goal of CQRS](https://vladikk.com/2017/03/20/tackling-complexity-in-cqrs#the-goal-of-cqrs) is `to represent the same data in multiple models` and that's it.

All use cases will be segregated into two groups: `Commands` that change data and `Queries` that return data. Each use case can be either command or query but never both.

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/7649677a-aa54-42de-b6f7-dbad0af44cb8/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200911%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200911T081029Z&X-Amz-Expires=86400&X-Amz-Signature=bdc21133330494e4475eedc62500726e30a1b3afbd4ec28e320f22a164bc8cde&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

**References**

- [A Visual Introduction to Event Sourcing and CQRS by Lorenzo Nicora](https://www.slideshare.net/opencredo/a-visual-introduction-to-event-sourcing-and-cqrs-by-lorenzo-nicora)
- [Event Sourcing - Martin Fowler](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Pattern: Event sourcing](https://microservices.io/patterns/data/event-sourcing.html)
- [Tackling Complexity in CQRS](https://vladikk.com/2017/03/20/tackling-complexity-in-cqrs/)
- [resolve - Fullstack CQRS, DDD, Event Sourcing framework for Node.js](https://github.com/reimagined/resolve)

## Write Side

- [Aggregates](https://github.com/crypto-com/chain-index-nextgen/wiki/Write-Side#aggregates)
- [Commands](https://github.com/crypto-com/chain-index-nextgen/wiki/Write-Side#commands)
- [Events](https://github.com/crypto-com/chain-index-nextgen/wiki/Write-Side#events)

## Read Side

- [View Model](https://github.com/crypto-com/chain-index-nextgen/wiki/Read-Side#view-model)

