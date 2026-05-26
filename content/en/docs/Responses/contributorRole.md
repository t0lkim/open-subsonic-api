---
title: "contributorRole"
linkTitle: "contributorRole [OS]"
opensubsonic:
  - Addition
description: >
  A contributor role with counts.
---

{{< tabpane persist=false >}}
{{< tab header="**Example**:" disabled=true />}}
{{< tab header="OpenSubsonic" lang="json">}}
{
    "songCount": 847,
    "albumCount": 98,
    "value": "producer"
}
{{< /tab >}}
{{< tab header="Subsonic" >}}
Does not exist.
{{< /tab >}}
{{< /tabpane >}}

| Field |  Type | Req. | OpenS. | Details |
| --- | --- | --- | --- | --- |
| `value` | `string` | **Yes** | **Yes** | The role name as stored by the server. Lowercase recommended (e.g., `producer`, `engineer`, `composer`). |
| `songCount` | `int` | **Yes** | **Yes** | Number of songs with at least one contributor in this role. |
| `albumCount` | `int` | **Yes** | **Yes** | Number of albums with at least one contributor in this role. |

{{< alert color="warning" title="OpenSubsonic" >}}
This is a new OpenSubsonic response type.
{{< /alert >}}
