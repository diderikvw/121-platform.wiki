This page describes how the statuses from the Twilio Messaging Service are mapped on the statuses of messages shown to users in the 121 Portal.

Statuses shown in 121 Portal:
1. Waiting: purple
2. Sent: green
3. Delivered: green
4. Failed: red
5. Read: green

Mapping 121 Portal Statuses to Twilio Statuses:

For SMS and Whatsapp:
1. accepted: Waiting
2. scheduled: Waiting
3. queued: Waiting
4. sending: Waiting
5. sent: Sent
6. delivery_unknown: Waiting
7. delivered: Delivered 
8. undelivered: Failed
9. failed: Failed

Only for Whatsapp:
1. read: Read


https://support.twilio.com/hc/en-us/articles/223134347-What-are-the-Possible-SMS-and-MMS-Message-Statuses-and-What-do-They-Mean-
