## Introduction

**Tracing Messages via Azure Communication Services (ACS)**

This section introduces tracing capabilities by leveraging Log Analytics with Azure Communication Services (ACS).

**Prerequisites**

Before proceeding, ensure the following prerequisites are met:

- Log Analytics must be enabled for the Azure Communication Services resource, as described in [Azure Communication Services – Enable Azure Monitor](https://learn.microsoft.com/en-us/azure/communication-services/monitor/azure-monitor?tabs=azure-portal).

**Note**: Although Event Hub or Blob Storage can also be used for diagnostic logging, Log Analytics will be used for this demonstration due to its interactivity.


**Transport Agent Requirements**

The Mass-Mailing PaaS On-Premises Connector must also be enabled to route traffic via ACS.
However, the tracing approach described here would apply equally to messages sent directly to ACS if only the Correlation ID is available.

In ACS, the Correlation ID (a GUID) corresponds to what is known as the Message ID or Network Message ID in the Exchange world — a unique identifier for a specific message.

**Initial Setup**

To start, a Transport Rule is configured to set the X-MassMailingPaaSOnPremConnector-Target header to ACS.ROUTING when the sender is NoReply.

The target domain can be any domain name, as long as it matches a configured Send Connector that you intend to leverage.
If no match is found, the system will fall back to using the default connector.

![image](https://github.com/user-attachments/assets/c988f9d2-c764-46ba-9e6d-417b4d4859ca)

**Configuring the Send Connector**

The Send Connector named "Send via ACS (MCAPS)" is configured to route outbound traffic to Azure Communication Services (ACS), as expected.
![image](https://github.com/user-attachments/assets/d241a632-57b0-4362-8459-ab5eb91a3f07)

In terms of routing, the connector is scoped to ACS.ROUTING, matching the domain value set previously in the X-MassMailingPaaSOnPremConnector-Target header.
![image](https://github.com/user-attachments/assets/9b87f382-7761-4da9-bd2e-f98642659d38)

For enhanced visibility, Verbose Logging has also been enabled at the Send Connector level.
While this step is optional, it will be used later to provide additional details in the screenshots.
![image](https://github.com/user-attachments/assets/6572e5ac-863d-4cb4-811d-f454c70165e7)

Next, a message is sent by the NoReply user (the only user in scope for the configured rule) to a Microsoft mailbox.
The subject line for this test message is:

Subject: Test to be sent via ACS at 1006
![image](https://github.com/user-attachments/assets/b9233fbf-958e-4cf6-9563-91de92a23b72)

**Reviewing Transport Logs**

To review the transport activity, the following command is used to query the Message Tracking Logs:

Get-MessageTrackingLog -Start ([System.DateTime]::Now.AddMinutes(-5)) -MessageSubject "Test to be sent via ACS at 1006" | Select Timestamp, EventId, Source, Sender, Recipients, MessageId, ServerHostname, SourceContext | Sort-Object Timestamp | FT -AutoSize

ℹ️ Some fields, such as Subject, were omitted from the query output to make space for ServerHostname and SourceContext.

In the results:

- Green highlights confirm that the message located matches the subject being traced.
- It also shows that the Agent was triggered — indicated by the SET ROUTE event performed by the agent, with the agent name visible in the SourceContext field.


Additionally:

- Red highlights show the relationship between the Message ID (first box), the server that accepted it (cosmic-* — referring to ACS infrastructure), and the Correlation ID returned by ACS after the message was accepted.

![image](https://github.com/user-attachments/assets/98fdf4e9-bee3-4723-b49f-d0a4a032412b)

In this case, the Message ID:
97f5254d647540a8a61afebc9b844d23@toniolo.dev maps directly to the Correlation ID f16d5b20-40f2-4e85-a238-41c2c1db1937 in Log Analytics.

As Debug Logging is enabled, the Event Log also records detailed information about the Transport Agent operations.
![image](https://github.com/user-attachments/assets/c2a755a5-c120-4e11-a92e-ffeca20df668)

In the Protocol Logs, the mapping between the Message ID and the Correlation ID is again visible.
![image](https://github.com/user-attachments/assets/b77a9c54-6e53-44f5-8708-64718e4618ec)

At this stage, it is confirmed that the message has been successfully accepted by Azure Communication Services (ACS).

**Querying Log Analytics**

By navigating to Azure Communication Services > Logs, it is possible to query Log Analytics configured for the ACS resource (per the prerequisites outlined earlier).
![image](https://github.com/user-attachments/assets/1390eb8d-6776-4f86-9587-6303157975a5)

For example, using the following query, the status of the message can be retrieved:
ACSEmailStatusUpdateOperational
| where CorrelationId == "f16d5b20-40f2-4e85-a238-41c2c1db1937"

![image](https://github.com/user-attachments/assets/e28e84bd-d843-4571-86c9-1dc3b2105830)

The query results show:
- Whether the message was placed "Out for Delivery" and later "Delivered"
- Whether it experienced a hard bounce or soft bounce
- Any status codes and status messages provided

**New Enhancements in ACS Logs**
It was also observed that ACS recently released an update exposing new fields:

- Recipient mail server details
- Original Message ID

Previously, these fields were left empty.
This enhancement now provides even more traceability directly in the logs.

![image](https://github.com/user-attachments/assets/e352c3d8-ca7a-4ff6-b5a0-ecb274507ae2)

**User Engagement Tracking**

If User Engagement is enabled in ACS, it is also possible to track:
- Whether the recipient opened the message
- Whether any links within the message were clicked

This can be queried with the following Kusto query:
ACSEmailUserEngagementOperational
| where CorrelationId == "f16d5b20-40f2-4e85-a238-41c2c1db1937"

**Summary**

By correlating the Message ID to the Correlation ID, it is possible to fully trace message delivery, status, and user engagement through Azure Communication Services and Log Analytics.
This capability enhances visibility across hybrid environments and simplifies troubleshooting for mass-mailing and transactional messaging scenarios.