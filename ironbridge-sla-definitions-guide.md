# Ironbridge Bank & Trust | SLA Definitions

## SLA Goals

| Priority | Time to First Response | Time to Resolution |
| :--- | :--- | :--- |
| **Critical** | 15 minutes | 4 hours |
| **High** | 1 hour | 8 hours |
| **Medium** | 4 hours | 2 business days |
| **Low** | 1 business day | 5 business days |

---

## Business Hours vs. 24/7
*   **Critical Priority:** Monitored **24/7**. Core banking functions being down can result in continuous damage or loss regardless of the hour.
*   **High, Medium, and Low Priority:** Monitored during **Business Hours**. These issues typically affect staff who are only working when the bank is open.

### Example Scenario: Branch Issue vs. Wire System Issue at 8:00 PM
*   **Branch Issue:** At 8:00 PM, branches are closed. The issue does not escalate further until the following morning.
*   **Wire System Issue:** This is prioritized because the system must be ready for the next business day. Outages at any hour can delay large money transfers or indicate potential security vulnerabilities.

---

## Pause Condition
The SLA clock is set to **pause** when a ticket is in a "Waiting on Customer" status. 
*   **Pause:** Triggered when information or action is required from the requester.
*   **Resume:** Triggered immediately once the requester replies.

---

## Response Goal vs. Resolution Goal
While resolution is the end objective, the **Response Goal** is vital for user experience. 
*   **Impact:** A quick response acknowledges the issue and reassures the user that their problem is being addressed.
*   **Communication:** Regular updates on changes and troubleshooting attempts prevent the user from feeling ignored, even if the resolution takes longer.