# Database practice platform

Plan for one open-source platform where people learn databases by doing exercises, not by reading chapters. Written 8 Dec 2026.

Reference: [gofunc](https://github.com/atharvamhaske/gofunc), MIT, by Atharva Mhaske. The UI and fonts below are taken from that repo and from the CSS served by [gofunc.xyz](https://gofunc.xyz) on 8 Dec 2026.

## 1. What this is

One place for database practice, from a first SQL query to replication and consensus.

Each lesson is an exercise. The learner is given a slow query, a wrong result, an N+1, a missing index, or a crash, and has to fix it or predict what happens. A short explanation comes after the attempt, not before it.

The loop, copied from how gofunc teaches:

1. One question.
2. Predict the outcome, or change the query, schema, or index.
3. Run it.
4. See the result: the query plan, the rows, the trace, or the error.
5. Open the broken version and compare it with the good one.
6. Explain what happened, then reveal the explanation.
7. A short check at the end.

## 2. UI and fonts, same as gofunc

Use gofunc's look. Do not copy its Go traces, its gopher art, or its name.

### Fonts

| Use | Font | Evidence |
|---|---|---|
| Body, sidebar, buttons, labels | Inter Variable | `web/src/style.css` sets `--font-sans: "Inter Variable"`. The live CSS loads `inter-latin-standard-normal`. |
| Code, SQL, plans, numbers in traces | JetBrains Mono Variable | `--font-mono: "JetBrains Mono Variable"`. The live CSS loads `jetbrains-mono-latin-wght-normal`. |
| Landing hero heading only | Geist Pixel (Circle) | `landing.css` hero `h1` uses `Geist Pixel`. The file is preloaded in `index.html`. |
| Not actually loaded | Geist Variable | Named on the sidebar category buttons, but no Geist Sans font file is served. Those labels fall back to Inter. Do not treat Geist Sans as the gofunc UI font. |

All three shipped fonts are under the SIL Open Font License 1.1 (`web/public/fonts/`).

Base size in the app shell is 13px. Numbers use tabular figures.

### Layout

Three panes, like the gofunc lab:

- Left: a collapsible sidebar of tracks and exercises, grouped by category, with a count on each group. Sidebar background is light gray (`#ececee`). The active item is white.
- Middle: the exercise. The question, the SQL or schema editor, and the three versions: Minimal, Realistic, Broken. gofunc stores these as `minimal`, `production` and `broken`, and labels `production` as "Realistic" in the UI.
- Right: the result. Tabs for the thing being inspected. For databases that means Result, Query plan, Trace, and Compare.

The middle and right panes have a drag handle to resize them. gofunc defaults the editor to about 58% of that split.

Colors: white page, near-black text (`#171717`), blue accent `#2563eb` for the running state, focus rings and progress. Waiting or warning states in the gofunc timeline use orange. Borders are light gray.

### What each exercise stores

gofunc keeps every lab in one JSON catalog (`web/public/labs.json`, 46 labs). Every lab has the same fields:

- `id`, `title`, `category`, `description`
- `question` and `answer`
- `diagram`, a one-line sketch, marked as conceptual rather than a real observation
- `prerequisites`
- `variants`: `minimal`, `production`, `broken`
- `productionNote`
- `experiments`: always 3 prompts
- `exercise`: explain the behavior using evidence
- `references`: links to primary docs

A database exercise should keep that shape, and add the fields an exercise needs to be checked:

- `setup`: schema and seed data
- `task`: what the learner must do, for example "add one index so this query stops scanning the table"
- `check`: how success is judged. For SQL, run the query and inspect the plan. For a prediction, compare with the recorded outcome.
- `hints`: hidden until asked
- `kind`: one of the exercise types in section 3

gofunc also has 34 "challenges", but those are links out to Fly.io Gossip Glomers and go-kata, not exercises inside the app. Keep database exercises inside this platform.

## 3. Exercise types

Practice replaces the chapter. Each type is something the learner does.

| Type | What the learner does | How it is checked |
|---|---|---|
| Add an index | A slow query is given. Add or change an index. | The plan changes from a scan to an index scan, and the result rows stay the same. |
| Fix the query | A query returns the wrong rows, is slow, or errors. Rewrite it. | Result matches the expected rows, and the plan or timing meets the goal. |
| Find the error | A query or schema fails. Say why, then fix it. | The error goes away and the result is correct. |
| Spot the N+1 | App code loads a list, then queries once per row. Rewrite it as one query or a join. | Query count drops to a fixed number, and the rows match. |
| Read the plan | Given a plan, predict whether an index is used, then run it. | Prediction matches the plan. |
| Predict, then run | Isolation, locks, replication lag, a crash. Guess first. | The trace shows what really happened. |
| Break it | Kill the writer, turn fsync off, delay a replica, hold a lock, partition nodes. | The failure is visible, then the fixed version is compared with it. |
| Choose the design | Pick B-tree or LSM, sync or async replication, hash or range partitioning, and run both. | The diff shows the cost of the choice. |

N+1 is an application bug, not a SQL syntax bug. The exercise should show the application loop beside the queries it sends, and count those queries.

## 4. How book exercises are made, and what to copy

DDIA does not ship a public official exercise set that this platform can reuse. The book's site, [dataintensive.net](https://dataintensive.net/), presents it as a book about trade-offs, not as a workbook. Community companions turn the chapters into practice in three ways:

- [ddia-study-lab](https://github.com/Hurdadd/ddia-study-lab): 43 short labs inside the chapters. You pick a decision, step through events, and watch a crash, a retry, or a lagging replica. A separate studio has 84 design exercises: draw a design, press Run, get a verdict. 27 stars, AGPL-3.0.
- [paramcodes/ddia](https://github.com/paramcodes/ddia): chapter pages with interactive tools, exercises whose hints and answers stay hidden until opened, and a quiz with an explanation after each answer. 0 stars.
- [Database Internals notes](https://gouravb20.github.io/learn/books/notes/database-internals/): chapter notes on Petrov's book, with 23 interactive labs such as B-tree splits, slotted pages, ARIES recovery, isolation anomalies, LSM compaction and Bloom filters, plus interview questions.

What to copy is the method, not the text:

- Put the exercise right after the idea, and keep the reading short.
- Make the learner choose or change something, then step the system forward.
- Hide hints and answers until the attempt is done.
- End with a question that asks for evidence, the way gofunc asks you to explain using a source line and the trace.

Do not copy book wording, figures, exercises, or chapter titles into the platform. Teach the concept, cite the book by name, and write original exercises. This is not legal advice.

## 5. Concept path, basics to distributed systems

The platform teaches the concept, then immediately gives an exercise on it. The path runs from a first table to a distributed SQL database. CockroachDB is the last stage, where the earlier ideas show up together in one real system.

Each concept page is short: the idea, one diagram, then the exercise. The exercise is the lesson.

### Stage A. Basics
1. **What a database stores.** Tables, rows, keys. Exercise: store records, then find one.
2. **SQL.** Select, filter, join, group, nulls. Exercise: fix a query that returns the wrong rows.
3. **Schema.** Primary keys, foreign keys, constraints, types. Exercise: find the error and fix the constraint.

### Stage B. Making queries fast
4. **Indexes.** B-tree indexes, composite column order, functions on indexed columns. Exercise: add an index so the plan stops scanning the table.
5. **Query plans.** Scan vs index scan, joins. Exercise: read a plan and predict whether the index is used.
6. **Application queries.** N+1, pagination. Exercise: replace one query per row with one query.

### Stage C. How the database stores and survives
7. **Storage.** Pages, logs, B-trees, LSM trees, compaction. Exercise: predict a page split, then make compaction fall behind.
8. **Durability.** Write-ahead log, fsync, crash recovery. Exercise: kill the writer mid-write, then recover.
9. **Transactions.** ACID, isolation levels, lost update, write skew, deadlocks, locks. Exercise: predict the anomaly, then prevent it.
10. **MVCC.** Row versions, snapshots, vacuum, bloat. Exercise: hold a transaction open and watch old versions stay.

### Stage D. Distributed systems
11. **Replication.** Leader and followers, sync vs async, replication lag, failover, split brain. Exercise: read your own write from a lagging replica, then lose acknowledged writes on failover.
12. **Partitioning.** Ranges vs hash, hot keys, rebalancing. Exercise: find the hot shard.
13. **Failures.** Networks delay and drop messages, clocks disagree, a node pauses. Exercise: predict whether a timeout means the node is dead.
14. **Consensus.** A majority must agree before a write commits. Leader election. Exercise: partition the leader and see which side can still commit.
15. **Distributed transactions.** Two-phase commit, a coordinator crash, locks held across nodes. Exercise: crash the coordinator and see what is left locked.

### Stage E. CockroachDB, where those ideas meet
CockroachDB is a distributed SQL database with a PostgreSQL-compatible SQL API. Its docs describe five layers: SQL, transactions, distribution, replication, and storage. Data lives in a sorted key-value map, split into contiguous chunks called ranges. Each range is replicated to at least 3 nodes by default. A write commits only after a majority of that range's replicas agree, using Raft. With 3 replicas, one node can fail and the range can still commit. If a majority is gone, writes stop so the cluster stays consistent.

Use it as the capstone, through exercises, not as a copied architecture chapter:

1. **Send SQL to any node.** Predict whether the node you connected to is the one that stores the row.
2. **Watch a range split.** Insert until a range grows and splits. Predict when the split happens.
3. **Kill one of three nodes.** Predict whether writes still commit. They can, because 2 of 3 is a majority.
4. **Kill two of three nodes.** Predict whether writes still commit. They should stop, to stay consistent.
5. **Read an old version.** Use `AS OF SYSTEM TIME` and predict which version comes back.
6. **Two transactions conflict.** Run concurrent serializable transactions and see a retry. CockroachDB supports `SERIALIZABLE` and `READ COMMITTED`.
7. **Compare with single-node Postgres.** Same SQL, different failure behavior. The exercise is the difference.

Limits to state in the product:
- CockroachDB is not open source in the usual sense. Since 15 Sep 2026, Cockroach Labs develops new CockroachDB and Pebble source privately. Current binaries use the CockroachDB Software License. Teach it from the public docs and from running a cluster. Do not vendor its source into this open-source platform.
- A CockroachDB cluster does not run inside a browser tab. Early Cockroach exercises can be simulations of ranges, replicas and quorums, drawn in the same trace view. A local 3-node cluster is the later real version.
- [Cockroach University](https://learn.cockroachlabs.com/) already has free browser labs, about 15 minutes each, aimed at using and operating CockroachDB. This platform's difference is the predict, break, and compare loop across the whole path, from SQL basics to that cluster.

Each exercise has Minimal, Realistic and Broken versions, three experiment prompts, a hidden explanation, and links to primary docs such as the PostgreSQL or SQLite documentation.

## 6. What runs where

- SQL exercises, indexes, plans, and N+1 can run in the browser with SQLite or Postgres compiled to WebAssembly. Postgres in the browser is real Postgres, but it is not a multi-process server, so replica and multi-session failures should be simulated or run locally.
- Storage, crash, replication and partition exercises can start as simulations that emit a trace, the same way gofunc shows a recorded trace. A local runner for a real database can come later.

## 7. First version

Ship the exercise engine and one track that shows the idea clearly: indexes, plans, and N+1.

Suggested first exercises:

1. Add an index so a lookup stops scanning the table.
2. Fix a composite index whose columns are in the wrong order.
3. A function on an indexed column makes the index unused. Rewrite the query.
4. An N+1 in application code. Replace it with one query.
5. Read a plan and predict whether the index is used.
6. Offset pagination gets slower on later pages. Change it.

Use the gofunc layout and fonts from section 2. No account. MIT license, with credit to gofunc for the lab format if its code is reused. gofunc is MIT, so reuse is allowed if the copyright notice is kept.

Then add storage, transactions, replication, consensus, and the CockroachDB capstone as broken-vs-fixed labs. The first six exercises stay the starting point, so the path has a small opening and a clear ending.

## 8. Sources

- gofunc repo: https://github.com/atharvamhaske/gofunc
- gofunc site: https://gofunc.xyz
- Lab catalog: `web/public/labs.json` in that repo
- Fonts: `web/src/style.css`, `web/src/landing.css`, live CSS `https://gofunc.xyz/assets/index-V2ybObEP.css`
- DDIA site: https://dataintensive.net/
- DDIA study lab: https://github.com/Hurdadd/ddia-study-lab
- DDIA study guide: https://github.com/paramcodes/ddia
- Database Internals notes: https://gouravb20.github.io/learn/books/notes/database-internals/
- CockroachDB architecture: https://docs.cockroachlabs.com/docs/stable/architecture/overview
- CockroachDB replication and Raft: https://docs.cockroachlabs.com/docs/stable/architecture/replication-layer
- CockroachDB consistency FAQ: https://docs.cockroachlabs.com/docs/stable/frequently-asked-questions
- CockroachDB source moved private, 15 Sep 2026: https://www.cockroachlabs.com/blog/source-code-protection/
- CockroachDB licenses: https://docs.cockroachlabs.com/docs/releases
- Cockroach University: https://learn.cockroachlabs.com/
