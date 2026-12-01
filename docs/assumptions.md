Assumptions and open questions



1\) Peak edits: 40/s combined, 20/s from the portal (the only ones that cost API calls). Quiet hour about 1/s. If peak outbound goes above about 70/s there is no headroom under the cap and we need coalescing.



2\) Webhook payload: changed fields only. If a full record arrives, diff it against the stored copy.



3\) Missed changes: a "changed since T" query exists on the Salesforce side. If not, a full reconciliation scan is the fallback.



4\) Same field edited by two portal users: the later save wins, both stay in history, the second user is not blocked.



5\) Portal edit time: the server stamps it at save under a row lock, and the actor is the authenticated session.



6\) Clock skew: Salesforce and portal clocks may differ, so Salesforce time is offset-corrected, and ties go to Salesforce.



Other open questions: external id or idempotent upsert for portal-created records, whether our own writes come back as webhooks, how webhooks are authenticated, whether the 100/s cap is shared, and batch endpoints.00

