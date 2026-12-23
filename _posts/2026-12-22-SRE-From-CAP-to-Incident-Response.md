---
title: "SRE Notes: From CAP Trade-offs to Incident Response"
description: "Use a checkout outage to understand SLIs, SLOs, SLAs, error budgets, the four golden signals, and incident response."
date: 2026-12-22 19:46:00 -0800
categories: [DevOps]
tags: [sre, monitoring, incident-response, distributed-systems]
---

Two customers in different regions click Buy at the same time. Both see one item left in stock. The regions have lost contact with each other.

We can let customers browse the store with a slightly outdated stock count. At checkout, we have to make sure we sell that last item only once. In site reliability engineering (SRE), we use these requirements to set service targets, decide when to page the on-call engineer and test our recovery procedures.

*The checkout incident is fictional. The figures and alert thresholds are examples.*

## 1. CAP trade-offs at checkout

Under the [CAP theorem](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf), a distributed system cannot guarantee both consistency and availability for every request during a network partition.

- Consistency (C) means linearizability. Operations appear to happen one at a time in an order that respects real time. If a read starts after a write finishes, it must see that write or a later one.
- Availability (A) means every request to a working node eventually gets a valid result. A node that returns an error for every request fails this test.
- Partition tolerance (P) accounts for the fact that groups of nodes can lose messages between them even when all the nodes are running.

Suppose the checkout service in West loses contact with the inventory service. What we can safely do depends on the operation.

| Operation | How we handle it in West |
| :--- | :--- |
| Display stock | Show the cached count and its age. Hide the count once it gets too old. |
| Reserve the last item | The inventory service must reserve the item in one atomic operation. If West cannot reach a majority of inventory replicas, stop confirming new reservations there. |
| Check a timed-out order | Look up the original order ID. Keep the status pending until we know the result. |

Even if checkout times out, the inventory service may have saved the reservation before the reply was lost or delayed. We keep browsing available, but we never bypass the reservation check.

## 2. SLI, SLO, SLA and error budget

CAP availability puts no time limit on a reply. For our checkout API, we want customers to get a correct answer within two seconds.

### How we count checkout attempts

A correct "sold out" response within two seconds counts as a good result. An HTTP 200 that confirms an order when the item was never reserved counts as a failure.

We count each valid checkout attempt at the gateway once, including timeouts. Internal retries use the same attempt ID. We use that ID to match the gateway log with the final order and reservation records. We use a separate end-to-end probe to catch failures that happen before requests reach the gateway.

In this example, our team and the store use the same measure over a rolling 30-day window.

| Term | What it means | Checkout example |
| :--- | :--- | :--- |
| SLI (service level indicator) | What we measure | The percentage of valid attempts that get a correct final result within two seconds. |
| SLO (service level objective) | Our internal target | At least 99.9% of attempts should meet that standard. |
| SLA (service level agreement) | Our commitment to the store | We promise at least 99.5%. Below that, the store qualifies for a credit of 10% of its monthly API fee. |
| Error budget | How many attempts can fall short while we still meet our SLO | `100% − 99.9% = 0.1%` of valid attempts. That allows 1,000 misses in 1,000,000 attempts. |

### Should we pause the release? Does the store get a credit?

Of the store's 1,000,000 valid attempts in 30 days, 900 had already missed the target before the outage in West. The outage added another 200. That brings our SLI to `(1,000,000 − 1,100) / 1,000,000 = 99.89%`.

We fell short of our 99.9% SLO by 100 attempts. We used 110% of our error budget, so under our release policy we put risky changes on hold and work on the fix first.

The store does not qualify for a credit because our SLI was still above the 99.5% we promised. With this volume of traffic, even 5,000 misses would put us exactly at 99.5%. The 5,001st miss would trigger the credit.

We use the stricter internal SLO to calculate our error budget. That gives us room to act before the credit clause applies. When comparing an SLO with an [SLA](https://sre.google/sre-book/service-level-objectives/), check which requests the agreement covers, what it excludes and how it defines the measurement period.

### When to page the on-call engineer

The outage used 20% of the 30-day budget on top of the 90% we had already spent. During the outage, 200 of the last 10,000 attempts missed the target. Dividing the observed failure rate by the rate our SLO allows gives us a burn rate of `2% / 0.1% = 20×`.

One [alerting rule](https://sre.google/workbook/alerting-on-slos/) pages the on-call engineer when the burn rate exceeds 14.4× over both the last hour and the last five minutes. The hour shows sustained impact. Checking the last five minutes helps avoid paging someone after the service has recovered.

For a slower, sustained loss of [error budget](https://sre.google/workbook/implementing-slos/), open a ticket. If we confirm that we sold the same item twice, page immediately, even when the overall SLI meets the SLO.

## 3. The four golden signals

Start at the gateway and follow the request from checkout to inventory. Compare the [four golden signals](https://sre.google/sre-book/monitoring-distributed-systems/) in West with those in East, the healthy region, over the same period.

| Signal | What we see in West | What to check first |
| :--- | :--- | :--- |
| Latency | Checkout p99 rises from 400 ms to 5 s. | Look at successful and failed requests separately. Trace a slow request. If most of the time goes into inventory calls, limit how long they can wait within the checkout deadline. |
| Traffic | Checkout attempts stay flat while inventory calls triple. | Compare the number of calls per attempt ID in each region. If retries account for the increase, retry at only one layer, limit the retry count and use backoff with jitter. |
| Errors | West returns more 504s. Some orders stay pending. | Group errors by route, region and version. Check whether the write committed. If the result is still unknown, retry only when the service can prevent duplicates with the original idempotency key. |
| Saturation | All 100 inventory connections are busy. The queue grows while CPU stays at 35%. | Check how long requests wait for a connection and how much capacity inventory has left. Limit the queue and drop low-priority work. A larger pool could overload inventory. |

A slow inventory call holds a connection longer than usual. Retries compete for the remaining connections. Once the pool fills up, even requests that would normally finish quickly have to wait.

To check whether this is happening, pick a slow checkout in West. Find where it waited in the trace and look up the same attempt ID in the inventory logs. Compare it with a successful checkout in East.

## 4. Incident response

### Confirm the impact and declare the incident

Check the result of a checkout probe against real orders. How many customers are affected, and in which regions? Is any order data at risk? Declare the incident and assign a severity level using the team's criteria. Escalate early if the impact is growing or another team owns the failing service.

In a major incident, the incident commander coordinates decisions. The operations lead manages changes while the communications lead keeps people informed. Use one incident channel and start a log right away. For each change, record the time, who made it, what they expected and what happened.

### Mitigate the outage while investigating timeouts

The operations lead pauses the rollout and limits retries. Before sending new checkouts to East, we check that it can reach a majority of inventory replicas and recognize the same order IDs. We also check how much extra traffic East can handle.

We move a small share of new checkouts first and watch East's queue and error rate before moving more. If the queue in East grows or the error rate goes up, we stop moving traffic. If East cannot take the load safely, affected customers can still browse while checkout remains unavailable.

At the same time, another engineer compares traces from both regions. Calls from West to inventory are timing out. A route change went live just before the first errors, so the engineer checks the route table for the affected checkout subnet. The inventory prefix is missing, which explains why West can no longer reach inventory.

The communications lead can give support an update while the engineers work on the route.

> 10:10 UTC. Since 10:02 UTC, some customers in West have been unable to complete checkout. Browsing still works. We are moving new checkouts to East and checking pending orders. Please ask customers with a pending order to check its status before trying again. Next update by 10:25 UTC.

### Restore the route and verify recovery

Check which routes the rollback will affect. Restore the last known good route and test connectivity to inventory from the affected subnet. Send a small share of traffic back to West, then increase it in stages.

West can show zero errors while East handles all the traffic. Before closing the incident, check how many customers are completing checkout in each region.

- Place a test order from West. Once both regions are handling their usual traffic volume, check that the success rate and latency for real checkouts have returned to normal.
- Check that inventory calls per checkout are back to baseline, the queue has drained and the connection pool has spare capacity.
- Match timed-out attempts to order and reservation records. Look for duplicate orders, missing confirmations and stock still reserved for abandoned orders.

Watch the service for the agreed observation period. Record any remaining impact on customers, assign the follow-up work and send a final update.

Google's guides on [incident response](https://sre.google/workbook/incident-response/) and [cascading failures](https://sre.google/sre-book/addressing-cascading-failures/) cover coordination and retry limits in more detail.

## 5. Root cause analysis and follow-up

The route update removed the inventory prefix from the West checkout subnet. The deployment check passed because the route table was still valid. It never tested whether checkout could reach inventory from that subnet.

The missing route also affected requests that shared the inventory connection pool. Slow calls held connections open while retries took up the remaining slots, so other requests had to queue.

Use the incident log to write a [blameless postmortem](https://sre.google/sre-book/postmortem-culture/). Include the timeline and the evidence for each finding. Record how the incident affected customers and how much of the error budget it used. Describe what helped the team recover, what slowed it down and which questions are still open.

| Action | Owner | Due | How to verify |
| :--- | :--- | :--- | :--- |
| Test inventory access from each checkout subnet during rollout. | Network team | Day 3 | A missing route stops the rollout in staging. |
| Limit retries and enforce one deadline across calls. | Checkout team | Day 7 | A slow inventory service no longer exhausts the pool in a load test. |
| Update the failover runbook and automate the pending-order report. | On-call lead | Day 14 | A second engineer runs a drill and accounts for every test order. |

Link the tickets and the updated runbook from the postmortem. Automating the report [reduces toil](https://sre.google/sre-book/eliminating-toil/). The on-call engineer can investigate orders with an unknown outcome without matching thousands of log entries by hand.

During the drill, simulate a network partition and repeat the two customers' requests for the last item at the same time. When we review the results, we should see at most one confirmation. After recovery, both customers should be able to check what happened to their orders.
