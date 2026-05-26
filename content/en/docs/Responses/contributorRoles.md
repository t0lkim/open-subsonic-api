---
title: "contributorRoles"
linkTitle: "contributorRoles [OS]"
opensubsonic:
  - Addition
description: >
  Contributor roles list.
---

{{< tabpane persist=false >}}
{{< tab header="**Example**:" disabled=true />}}
{{< tab header="OpenSubsonic" lang="json">}}
{
    "role": [
        {
            "songCount": 4521,
            "albumCount": 312,
            "value": "artist"
        },
        {
            "songCount": 847,
            "albumCount": 98,
            "value": "producer"
        },
        {
            "songCount": 1893,
            "albumCount": 201,
            "value": "composer"
        },
        {
            "songCount": 612,
            "albumCount": 74,
            "value": "engineer"
        },
        {
            "songCount": 1102,
            "albumCount": 143,
            "value": "lyricist"
        }
    ]
}
{{< /tab >}}
{{< tab header="Subsonic" >}}
Does not exist.
{{< /tab >}}
{{< /tabpane >}}

| Field |  Type | Req. | OpenS. | Details |
| --- | --- | --- | --- | --- |
| `role` | Array of [`contributorRole`](../contributorrole) | No | **Yes** | List of contributor roles |

{{< alert color="warning" title="OpenSubsonic" >}}
This is a new OpenSubsonic response type.
{{< /alert >}}
