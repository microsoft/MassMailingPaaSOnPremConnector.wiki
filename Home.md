## Description of the Solution

This is a Mass-Mailing PaaS On-Premises Connector which through a Transport Agent for Microsoft Exchange Server allows incompatible devices such as the ones not capable of authenticating via Username and Password, those relying on IP-based authentication, those reliant on Certificate Authentication, or other authentication mechanisms to leverage public cloud email Mass-PaaS.

To provide this functionality, Microsoft Exchange will act as a bridge between the devices/applications and chosen Mass-Mailing PaaS, intercepting messages during transport and re-routing the same to chosen endpoint. This, practically, is an implementation of what is commonly referred as "Conditional Routing".

If Conditional Routing is not required, and all the traffic traversing the messaging infrastructure has to be relayed to public cloud email PaaS (such as Azure Communication Services Email), then the usage of the Mass-Mailing PaaS On-Prem Connector might not be necessary and the solution can be implemented directly with Microsoft Exchange (or any other Mail Transport Server) by setting the chosen Mass-Mailing PaaS service as the downstream smart-host on the MTA directly.

## Table of Content
1. [Home](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki)
2. [Value Proposition](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/01.-Value-Proposition)
3. [Solution Description](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/02.-Solution-Description)
4. [Content of the solution](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/03.-Content-of-the-solution)
5. [Installation](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/04.-Installation)
6. [Configuration](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/05.-Configuration)
7. [Removal](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/06.-Removal)
8. [Troubleshooting](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/07.-Troubleshooting)
9. [Advanced Scenarios ‐ Journaling](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/08.-Advanced-Scenarios-%E2%80%90-Journaling)
10. [Advanced Scenarios - Data-Loss Prevention (DLP)](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/09.-Advanced-Scenarios-%E2%80%90-Data%E2%80%90Loss-Prevention-(DLP))