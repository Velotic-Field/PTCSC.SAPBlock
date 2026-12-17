# PTCSC.SAPBlock

This ThingWorx building block retrieves data from an SAP NetWeaver Application Server for ABAP 7.52 using OData and ThingWorx Integration Runtime. It converts SAP responses into InfoTables and includes a mashup for viewing sales orders and business partners.

[Release v1.0.0](https://github.com/Velotic-Field/PTCSC.SAPBlock/releases/tag/v1.0.0) · [User manual](https://github.com/Velotic-Field/PTCSC.SAPBlock/releases/download/v1.0.0/PTCSC.SAPBlock_UserManual_V1.0.0_UserManual.docx)

## Requirements

The manual documents ThingWorx 9.4.1, Common Building Blocks and Solution Framework 1.2.1 b01, and Integration Runtime 8.0.14. You need a reachable SAP OData endpoint and an account authorized to read the sample entities.

## Install and try the demo

1. Install the base building blocks and import `PTCSC.SAPBlock_V1.0.0.xml` using Composer.
2. Start ThingWorx Integration Runtime. In Composer, open `DemoSAPODataConnector` and configure the server and login for your SAP instance.
3. Run `ValidateConnection` on the connector, then run `RefreshEndpointCache`. Use `GetEndpointList` to see which routes are available in your instance.
4. Open `PTCSC.SAPBlock.Main_MU` to view the sample sales-order and business-partner tables.

The parsed read services include `GetParsedBusinessPartnerSet`, `GetParsedProductSet`, and `GetParsedSalesOrderSet`. Consult the manual before mapping additional OData routes.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
Licensed under the MIT License (see LICENSE). Copyright © 2026 InnovatePro Management USA LLC d/b/a Velotic.
<!-- VELOTIC-LEGAL-END -->
