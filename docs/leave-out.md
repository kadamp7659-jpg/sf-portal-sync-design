Left out of this weekend's work



- Deletes in either system: a record deleted on one side stays live on the other, and nothing syncs the removal.

- Intermediate Salesforce edits during an outage: if Salesforce has no queryable field history, only the final value is recovered and a history_gap row marks the loss, so the client cannot say who changed a field mid-outage.

- Re-evaluating offset_uncertain decisions: they are listed for manual review, so a wrongly ordered near-tie stays wrong until someone fixes it.

- Near-tie loss notice: when a finance save lands within 2 s of a Salesforce edit to the same field, Salesforce wins, the save returns success, and the user only sees the other value on reload. The value is kept in field_history as lost_near_tie. A notice or toast after save is the first thing to add.

- Warning a second portal user about a conflicting save: last save wins with both values in history, so a user can overwrite a colleague's edit without knowing. The version counter makes a 409 path a small later addition.

- Rejected parent create: if Salesforce rejects a customer create, its contacts stay in the outbox with a parent that has no sf_id. An alert fires at 10 minutes and the fix is manual. There is no quarantine or user-facing error, and a user who keeps editing the record can only trigger another create attempt, never an automatic one.

- Duplicate-record cleanup when Salesforce has no external id: a timed-out create can leave two Salesforce records. We detect it, we do not merge.

- A sales edit to the same value we just pushed: it is dropped as an echo, so that user's history row is lost although the value is identical.

- Rejected portal values: the portal keeps showing the rejected value, flagged in field_state, with no message to the finance user and no automatic revert. The client loses a consistent view of that field until someone edits it again.

- Salesforce owners with no portal user: the owner shows the Salesforce id and nothing reassigns it.

- Backlog coalescing as a planning input: the drain plan is 144 minutes worst case, and savings on hot records are upside only.

- Salesforce daily API quota and a quota shared with other integrations: the design assumes a dedicated 100/s and no daily cap, so a shared or capped org drains slower.

- Initial 5M load: assumed already done and mapped. If the portal is the empty side, loading from Salesforce at 2,000 per page is 2,500 requests, 36 s of API time, and about 17 minutes of Postgres apply at 5,000 rows/s. If Salesforce is the empty side, one record per call at the 50/s spare budget is 5,000,000 / 50 = 100,000 s, about 28 hours, and it competes with live sync for the cap.

- History archival: history is partitioned monthly and kept, with no archive tier or purge. Replay of inbox_dead is a manual job.

- Real Salesforce load test, second region, visual UI and login screens: out of scope by the brief, so behavior at real rate-limit responses is only tested against our fake CRM.

- Clock accuracy beyond the offset estimate: with no Salesforce per-record version, a real clock step leaves cross-source decisions uncertain for about 2 minutes.





Canary rule and accepted detection time



Canary misses count only while the sender is alive (heartbeat in the last 30 s) and the API is succeeding (more than 50 percent of calls succeeded in the last 60 s). While either gate is closed, misses are not counted and the counter resets. A dead sender or a failing API has its own pages.



A silent loss of webhooks is detected in about 180 s, up to 190 s counting the 10 s echo wait. Until then, Salesforce-originated edits are missing from the portal and the 30 s target is broken. At the page, or on any sender restart, catch-up runs from sync_cursor and recovers the window.



The 180 s is a tuning choice. One canary call a minute is 0.017 requests/s, so the cap is not the reason. The window must outlast webhook lag episodes, which we assume last up to 60 s, so three misses at 60 s spacing avoid paging on a lag episode. We adjust it from the measured lag distribution after the first week.

