\# Functional Escalation: Check Scanner Batch Upload Failure

\## Escalation Context

**\*\*Who did I escalate to?\*\***

I escalated to the scanner vendor’s tier 3 engineering team.

**\*\*Why did this exceed what I could resolve myself?\*\***

I ruled out everything on our side, and the failures point to the vendor’s clearing server timing out on large batches. I don’t have access to their server or logs, so only they can find and fix the cause.

\---

\## Escalation Note

**\*\*Issue:\*\*** The Panini Vision X check scanner at our Elm Street branch intermittently fails to upload  larger batches with ERR\_BATCH\_TIMEOUT\_504.

**\*\*Impact:\*\*** The Elm Street head teller can’t reliably process end of day deposits, so for three weeks she has been driving deposits to our Maple Avenue branch every afternoon.

**\*\*What I tried and what happened:\*\***

1\. Ran the local diagnostic tool and the scanner passed its mechanical self-tests.

2\. Scanned 3 checks and the batch uploaded fine.

3\. Ran a 25 check test batch and it timed out on check 18.

4\. Cleared the app cache, uploaded the driver from v5.2.1 to v5.2.3 and connected it directly over Ethernet. A 20 check batch worked the first time and failed with the same 504 error the second time.

**\*\*What I ruled out:\*\*** The scanner hardware, the USB connection, the driver, and our local network. Small batches of 1 to 3 checks always work, and the failures only happen on larger batches.

**\*\*What I need from you:\*\*** Please check clearing endpoint logs for timeouts on batches from our branch, tell us if there is a batch size or timeout limit we are hitting, and give us a timeline for a permanent fix. I have the teller logging the timestamp, check count, and error text for every new failure and can send that over as it comes in.

