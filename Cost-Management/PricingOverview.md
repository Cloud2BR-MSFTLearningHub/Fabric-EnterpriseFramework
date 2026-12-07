# Microsoft Fabric Pricing - Overview

[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Use this guide to understand the main cost components. Prices, feature requirements, and offers change: use the [Fabric pricing page](https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/) and [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/) for your region and agreement.

## Overview

A Fabric capacity is a resource pool assigned to workspaces. F SKUs provide different numbers of **capacity units (CUs)**; for example, F64 provides 64 CUs. Compare [current SKUs and licensing requirements](https://learn.microsoft.com/en-us/fabric/enterprise/licenses), rather than treating a SKU as a fixed number of concurrent users or assuming that all experiences have identical prerequisites.

F capacities are Azure resources billed on a pay-as-you-go basis, with a reservation option. Separately, users may need Power BI Pro or PPU licenses depending on what they create, share, or consume. F64 or larger can support free-license viewing of supported Power BI content with appropriate permissions; authoring and sharing have different requirements.

<https://github.com/user-attachments/assets/83447901-2227-4cf3-a89c-c8ee57d50009>

## Reservations & Capacity

A [Fabric capacity reservation](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/fabric-capacity) is a commitment for a quantity of CUs in a region. It applies a discount to matching eligible capacity usage; it is not itself a Fabric capacity. Create and manage F capacities as Azure resources, then assign workspaces to them.

### Scope Assignment in Reservations

The reservation's benefit scope determines which matching resources can receive its discount; check the supported scopes and terms when purchasing. Eligible capacities can use the reservation across SKU sizes. Unused reservation hours don't carry forward, and a capacity larger than the matching reservation can have uncovered usage billed at pay-as-you-go rates. Consider utilization before committing.

Reservation cost can be shown amortized over its term in Cost Management. Amortized reporting is not the same as the actual payment schedule; verify the available billing frequency for your agreement.

## Additional Costs

Fabric workloads consume capacity according to their [operation consumption rates](https://learn.microsoft.com/en-us/fabric/enterprise/fabric-operations). Operation names in a capacity report do not mean every operation creates a separate overage charge. Monitor utilization and throttling using the [Fabric Capacity Metrics app](https://learn.microsoft.com/en-us/fabric/enterprise/metrics-app); overconsumption can be smoothed and result in throttling.

Storage, OneLake operations, networking, licenses, and other services may have separate charges. Check applicable meters and current pricing. Mirrored-data storage allowances apply only to eligible mirrored data, not all OneLake storage. Mirroring provides analytics access, not an operational backup or failover guarantee.

Pausing an F capacity can make its content unavailable. Remaining smoothed consumption and overages are billed when pausing, and storage and other charges can continue. A reservation commitment also continues while the capacity is paused. See [pause and resume](https://learn.microsoft.com/en-us/fabric/enterprise/pause-resume) and the reservation terms.

## E.g F64

### Included in F64 Reserved Capacity

An F64 capacity provides 64 CUs for supported Fabric operations. A matching 64-CU reservation can discount its eligible capacity charges, subject to the reservation's region, scope, and terms. It doesn't create the capacity or add 64 CUs on top of it.

### What's NOT Included in the Flat Rate

Budget separately for applicable storage, network, per-user licenses, and other services. Actual prices and discounts vary by region and commercial agreement. Use the pricing calculator and validate costs in Azure Cost Management instead of relying on a fixed historical dollar amount.

## Related resources

- [Microsoft Fabric pricing](https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/)
- [Capacity metrics app](https://learn.microsoft.com/en-us/fabric/enterprise/metrics-app)
- [Budget and alerts](./BudgetAlerts.md)
- [Billing report](./BillingReport.md)
- [Capacity alerts](../Monitoring-Observability/StepsCapacityAlert.md)
