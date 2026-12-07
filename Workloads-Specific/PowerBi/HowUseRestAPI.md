# How to Use the Power BI REST API

The [Power BI REST API](https://learn.microsoft.com/en-us/rest/api/power-bi/)
provides programmatic access to supported Power BI resources. Authenticate with
Microsoft Entra ID and grant only the permissions required by each endpoint.
Endpoint permissions, tenant settings, pagination, and limitations vary.

## Throttling and reliable calls

- Check the documentation for each endpoint, for example
  [Get Scan Result](https://learn.microsoft.com/en-us/rest/api/power-bi/admin/workspace-info-get-scan-result#limitations).
  Do not assume one request limit applies to every API.
- On HTTP 429, wait for the `Retry-After` interval before retrying. Bound retries,
  handle non-throttling errors explicitly, and avoid retrying non-idempotent
  operations without understanding their effects.
- Reduce unnecessary calls with caching, endpoint-supported filters, and
  pagination. Do not distribute requests across accounts to evade limits.
- Use batching only when the specific API documents a supported batch endpoint.
  Microsoft Graph batching does not imply that the Power BI REST API supports
  the same `$batch` route.

## References

- [Power BI REST API and throttling](https://learn.microsoft.com/en-us/rest/api/power-bi/)
- [Reports operations](https://learn.microsoft.com/en-us/rest/api/power-bi/reports)
- [Datasets operations](https://learn.microsoft.com/en-us/rest/api/power-bi/datasets)
- [Enhanced refresh with the Power BI REST API](https://learn.microsoft.com/en-us/power-bi/connect-data/asynchronous-refresh)
