We have a very basic rule in this repository about what versions of Chocolatey CLI are supported.

We consider the last version of Chocolatey CLI to be supported, as well as any version that was the latest in the past 12 months. In other words, when a new version of Chocolatey CLI is released, the Support Ends date is set for `1 year - 1 day` _after_ that release date. For example, if the release date of the new version is `2025-05-12`, the Support Ends date of the prior version will be `2026-05-11`.

Take for instance, the current date is 2025-07-12, CLI v2.3.0 was released 2024-06-05 and v2.4.0 was released 2024-11-12.
In this case, the supported versions would be both CLI 2.4.0 and 2.3.0, but once we get to the date of 2024-11-12, only v2.4.0 would be supported in this case.

Pre-Releases versions are not something we will support.

The following table, updated on February 28th, 2025, shows the current status of supported Chocolatey CLI versions and when we will stop supporting these versions in this repository.

|Version|Released  |Support Ends|
|:-----:|:--------:|:----------:|
|2.5.1  |2025-09-03|    TBA     |
|2.5.0  |2025-07-09|2025-09-02  |
|2.4.3  |2025-02-27|2026-07-08  |
|2.4.2  |2025-01-31|2026-02-26  |
|2.4.1  |2024-12-04|2026-01-30  |
|2.4.0  |2024-11-12|2025-12-03  |
|2.3.0  |2024-06-05|2025-11-11  |

Any older versions are to be considered unsupported, and issues created for these versions may result in them being closed without a response.