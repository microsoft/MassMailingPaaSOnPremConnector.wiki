## Introduction

**Sender Domain Rewriting Transport Agent**

Similar to the Recipient Domain Rewriting Agent, this Transport Agent provides domain rewriting capabilities.
However, instead of modifying the recipient domain, this agent rewrites the sender domain.

While Exchange Edge Transport servers already provide sender rewriting functionality, their implementation is more advanced: they maintain tracking of local-parts to avoid duplication, ensuring that two different users with the same local-part do not accidentally share an outbound address.
This Mass-Mailing PaaS On-Premises Connector agent does not manage local-part duplication. It simply rewrites the sender domain based on a specified mapping.

For example, if the original sender is sender@domain.com and the Transport Agent receives the instruction (via the X-MassMailingPaaSOnPremConnector-SenderRewriteMap header) to replace domain.com with domain.net, the email will be received as if it was sent from sender@domain.net.

Header: X-MassMailingPaaSOnPremConnector-SenderRewriteMap

**Header Format**

For the example above, the header value would be:
domain.com=domain.net;

- Source and target domains must be separated by an =.
- Each source-target pair must be separated by a ;.
- A trailing ; is optional.

**Lab Testing Example**
In a lab environment, the following header value was used:

toniolo.dev=toniolo.cloud;

In this case:
- toniolo.dev is the Active Directory forest domain.
- toniolo.cloud is an additional accepted domain configured within the same environment.

## Configuration

**Transport Rule Configuration**

As with previous examples, the process begins by creating a Transport Rule to set the X-MassMailingPaaSOnPremConnector-SenderRewriteMap header.
In the lab environment, this rule was triggered when the sender was NoReply.

![image](https://github.com/user-attachments/assets/ff43505e-a286-4ad0-8563-79a1c04fd22c)

**Testing and Validation**

After installing and enabling the Transport Agent, it is ready to process messages.
![image](https://github.com/user-attachments/assets/2635858f-6b81-47bc-a6ff-bdf69ec4e0ed)

The NoReply user account is associated with the toniolo.dev domain.
![image](https://github.com/user-attachments/assets/97883c0c-424d-49ad-99cb-7d6564f79256)

There are no aliases or references to the toniolo.cloud domain for this user.
![image](https://github.com/user-attachments/assets/5569da8b-2632-483a-8e52-b78c76105576)

A test email is sent via OWA from NoReply to a Microsoft mailbox.
![image](https://github.com/user-attachments/assets/24dd4498-402d-4e80-b26b-fac17f9da3d5)

During transport, the sender domain is successfully rewritten from toniolo.dev to toniolo.cloud, as configured.
![image](https://github.com/user-attachments/assets/ba605da5-6ae8-4620-a1e5-bcb3c968371a)

On the recipient side (Microsoft mailbox), the email is received from NoReply@toniolo.cloud, confirming that the sender domain was correctly rewritten.
![image](https://github.com/user-attachments/assets/a13d44af-3433-47ef-9635-4148b8da5bfe)

As before, with Debug Logging enabled, an Event Log entry is generated, detailing the changes performed by the Transport Agent.
![image](https://github.com/user-attachments/assets/d9ee434f-ddf8-4f71-abb9-0fca17d9a708)

Summary
With the Sender Domain Rewriting Transport Agent successfully installed and configured, sender domains can now be dynamically rewritten during message transport based on flexible rules.
This approach enables greater control over outbound message addressing without requiring changes to client applications or source configurations.

If needed, further tuning or exception handling can be achieved by adjusting the associated Transport Rules or header mappings.


