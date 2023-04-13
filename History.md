Modern software deployment regularly requires persistent data storage.  Especially in early stages, designs are not finalized when coding starts, while future needs and directions are unclear and require flexibility.

Historically, projects would use a highly-structured schema (often some flavor of SQL), which offers high-performance and low-cost, but the very nature of the approach can require a lot of resources to configure initially and maintain through the ongoing design iterations and releases.

Recently, the idea of a schema-less data storage has been gaining popularity and seeing increasing deployments.  Often referred to as "No-SQL" or Document Storage, it trades the effort of maintaining the schema throughout the system for additional storage and processing needs.  As such, it often trades the programming costs with ongoing usage costs.

Mini Document Storage was born out of the vision of having a high-performance Document Storage system while minimizing ongoing usage costs and being as easy to use as possible.  The provided implementations have been coded from the beginning with performance as a priority and leverage a low cost (often free) foundation to achieve the vision.
