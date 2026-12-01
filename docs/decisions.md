Decisions



Subproblem order (riskiest first)



1\) Contract assumptions and fake CRM: external id, echo behavior, changed-since query, Date header, 429. These decide how hard identity and catch-up are.



2\) Data model: internal UUID, per-field state, append-only history. Every later rule keys on them.



3\) Conflict rule with a stubbed clock offset. It is the riskiest rule and everything depends on it.



4\) Inbox: durable store before 200, dedupe by eventId, per-field staleness.



5\) Loop prevention, inbound side: equal-value no-op, cancel on win, privileges so the apply path cannot enqueue a push.



6\) Outbox and sender: pointer rows, supersede, per-record lease, rate limiter, push ledger, restart durability.



7\) Salesforce id mapping: create retry, webhook before id is stored, contact before its customer.



8\) Real offset estimation, replacing the stub.



9\) Catch-up read path after an outage.



10\) Outage drain, repair path and the drain arithmetic.



11\) Monitoring last, with metric hooks added as each step lands.

