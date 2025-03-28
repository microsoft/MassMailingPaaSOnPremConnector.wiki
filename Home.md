## Description of the Solution

This is a Mass-Mailing PaaS On-Premises Connector, which integrates with Microsoft Exchange Server through a Transport Agent. It allows incompatible devices, such as those not capable of authenticating via Username and Password, those relying on IP-based authentication, and those reliant on Certificate Authentication or other mechanisms, to leverage public cloud email Mass-PaaS.

To provide this functionality, Microsoft Exchange acts as a bridge between devices or applications and the chosen Mass-Mailing PaaS. It intercepts messages during transport and re-routes them to the designated endpoint. This is, practically speaking, an implementation of what is commonly referred to as 'Conditional Routing'.

If Conditional Routing is not required and all messaging traffic must be relayed to a public cloud email PaaS (such as Azure Communication Services Email), then the Mass-Mailing PaaS On-Prem Connector may not be necessary. Instead, the solution can be implemented directly with Microsoft Exchange (or any other Mail Transport Server) by configuring the chosen Mass-Mailing PaaS as the downstream smart host on the MTA.

## Table of Contents
1. [Home](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki)
2. [Value Proposition](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/02.-Value-Proposition)
3. [Solution Description](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/03.-Solution-Description)
4. [Content of the solution](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/04.-Content-of-the-solution)
5. [Installation](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/05.-Installation)
6. [Configuration](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/06.-Configuration)
7. [Removal](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/07.-Removal)
8. [Troubleshooting](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/08.-Troubleshooting)
9. [Advanced Scenarios ‐ Journaling](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/09.-Advanced-Scenarios-%E2%80%90-Journaling)
10. [Advanced Scenarios - Data-Loss Prevention (DLP)](https://github.com/microsoft/MassMailingPaaSOnPremConnector/wiki/10.-Advanced-Scenarios-%E2%80%90-Data%E2%80%90Loss-Prevention-(DLP))