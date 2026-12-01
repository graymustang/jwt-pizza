# Incident: 2026-12-01

## Summary

On December 1, 2026, JWT Pizza had an incident where pizza orders failed because of intentional chaos injection at the JWT Pizza Factory. The website and backend were still accessible, but some orders couldn't be fulfilled. I looked into the issue using Grafana logs, alerts, and API testing. I resolved the incident at 2:52 PM MST and verified that pizza orders worked again.

## Detection

I was monitoring the application during the testing window (8am to 3pm) and periodically testing pizza orders. When I tried to order through the website, I got the message `Failed to fulfill order at factory`.

The JWT Pizza Chaos and JWT Pizza Creation Failures alerts both started firing, and I then got an SMS notification. The factory logs showed HTTP 500 responses with the message `chaos monkey`.

## Impact

Affected pizza orders couldn't be fulfilled by the Pizza Factory. The backend and website were still accessible, so the incident didn't cause complete failure. The total number of affected customers and orders was not established. Traffic was pretty low during the testing window, so the exact start time of the failure couldn't be determined.

## Timeline

Times are in MST.

| Date and time | Event |
| --- | --- |
| November 30, 2026 | Tested the chaos endpoint, configured Grafana alerts, and verified SMS notifications. |
| December 1, 1:54:47 PM | Successfully placed order 610. The application and factory both returned a 200. |
| December 1, about 2:40 PM | Grafana started showing incident related alert activity. |
| December 1, about 2:41–2:42 PM | The HTTP error rate and pizza creation failure alerts started firing. |
| December 1, 2:49:05 PM | Factory logs showed a 500 response with the message `chaos monkey` for order 614. |
| December 1, before 2:52 PM | Identified the recovery URL in the factory logs and failed order API response. |
| December 1, 2:52 PM | Opened the recovery URL and got a confirmation that the problem was resolved. |
| December 1, after 2:52 PM | Successfully placed another pizza order to verify recovery. |

I also received an SMS notification and acknowledged and resolved both Grafana alerts. The exact notification and acknowledgment times aren't recorded.

## Response

I tested the application through the frontend website and backend API to figure out where the failure was coming from. After seeing that pizza orders were failing, I used Grafana Explore to look at the factory logs.

The logs showed that the factory was returning HTTP500 responses. I then looked at the failed API response and found the `followLinkToEndChaos` property, which had a recovery URL supplied by the factory.I opened up the recovery URL and got a message that the application could successfully do pizza orders again. I also acknowledged and resolved the alerts in Grafana.

## Root cause

The root cause was an intentional chaos injection at the JWT Pizza Factory. The factory returned HTTP 500 responses had the message `chaos monkey`, which stopped pizza orders from being fulfilled. So the root cause was pretty obvious. The failure came from the factory instead of my application. I didn't have to change any code to fix the issue.

## Resolution

At 2:52pm MST, I opened the recovery URL provided by the Pizza Factory. The factory returned the following:

> Problem resolved. Pizza is back on the menu!

I verified recovery by successfully ordering a pizza through the website. I acknowledged and resolved both Grafana alerts. No code changes or restarts were needed to resolve the incident. Based on the observed alert activity around 2:40pm, the incident was resolved about 12 minutes later. The exact time the factory initially injected the failure is not known.

## Prevention

The intentional factory failure couldn't be prevented just from my application. But more consistent simulated traffic during the testing window would help see failures sooner. There were gaps in order traffic during this, which maybe could have delayed detection if the factory failed while there were no orders were being placed.

Having SMS notificaitons and factory logs also help to identifyt and diagnose incidents in the future should there be more.


## Action items

- Improve the consistency of simulated order traffic during future testing periods.
- Continue monitoring HTTP error rates and pizza creation failures.
- Make sure that Grafana alerts sense SMS notifications.
- Review alert thresholds to make sure failures can be detected if there are periods of low traffic.
- Document the factory troubleshooting and recovery process for future incidents.

## Alerting changes

Before the incident, I set up Grafana alerts for HTTP error rates, pizza creation failures, request latency, CPU usage, and memory usage.
The JWT Pizza Chaos and JWT Pizza Creation Failures alerts fired during the actual incident, and I got sent an SMS notification. Both alerts were acknowledged and resolved. No further alert rule changes were necessary to detect this incident. More consistent traffic and a review of low- olume alert thresholds are probably recommended improvements.
