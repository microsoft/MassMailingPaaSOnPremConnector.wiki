**Recipient Domain Rewriting Transport Agent**
 
This Transport Agent (TA) enables recipient domain rewriting for any given message.

A typical use case for this functionality is found at Cleveland Clinic, where applications are not permitted to send messages directly to domains such as gmail.com or hotmail.com unless the messages have first been scanned for DLP compliance.
To enforce this, applications are configured to send to domains like gmail-com.invalid or hotmail-com.invalid. This ensures that if a message bypasses DLP inspection, it fails delivery.
During transport, at the outermost hop via Mimecast, domain translation is performed.

For example:

- kristy@gmail-com.invalid is translated to kristy@gmail.com
- tommaso@hotmail-com.invalid is translated to tommaso@hotmail.com

While Exchange Edge Transport servers support address rewriting ([Address rewriting on Edge Transport servers | Microsoft Learn](https://learn.microsoft.com/en-us/exchange/architecture/edge-transport-servers/address-rewriting?view=exchserver-2019)), this functionality does not modify the RCPT TO and TO fields for outbound messages.
This limitation led to the development of custom solutions to fill this gap.

The Transport Agent presented here extends earlier approaches by enabling dynamic control through Transport Rules.
Unlike earlier versions where mapping values and exceptions were hardcoded, this implementation allows for full flexibility: mappings are specified at runtime through a header.

Header: X-MassMailingPaaSOnPremConnector-RecipientRewriteMap

**Header Format**

For the Cleveland Clinic example, the header value would be:

gmail-com.invalid=gmail.com;hotmail-com.invalid=hotmail.com;

- Source and target domains must be separated by an =.
- Each source-target pair must be separated by a ;.
- A trailing ; is optional.

**Lab Testing Example**

In a lab environment, the following header value was tested:

gmail.com=hotmail.it;invalid=microsoft.com;

During testing:
A message sent to kavejo@gmail.com was successfully translated and delivered to kavejo@hotmail.it.
Similarly, a message sent to totoni@invalid was translated and delivered to totoni@microsoft.com. 

**Example Transport Rule**

Below is an example of a Transport Rule configured to apply recipient domain rewriting for a specific sender.

![image](https://github.com/user-attachments/assets/1c4c2455-61b2-4696-aff3-1d33f04a01b3)

**Testing and Validation**

After enabling the Transport Agent, it is ready to process messages.
 
![image](https://github.com/user-attachments/assets/6e72e7d3-88f7-47cb-aed5-b37c2e81ac2a)

A test email was then sent to a Gmail account using the NoReply address via OWA.
![image](https://github.com/user-attachments/assets/b7c44302-18b7-4121-a5d1-ed5682dbc4e9)
 
During transport, the recipient domain was successfully rewritten from gmail.com to hotmail.com, as configured.
![image](https://github.com/user-attachments/assets/5859a224-2e79-4bc0-815a-a20c83dc89ae)
 
Since Debug Logging was enabled, the Event Log captures detailed information about the agent's operations, including a record of the domain rewriting action performed.
![image](https://github.com/user-attachments/assets/553d6a61-e543-47a7-b48f-09efcbcf82b1)
 
The agent rewrites both:

- P1 (RCPT TO) envelope address
- P2 (TO, CC, and BCC) header addresses

This ensures complete and consistent domain rewriting across all recipient fields.