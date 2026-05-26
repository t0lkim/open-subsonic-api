---
title: "getContributorRoles"
linkTitle: "getContributorRoles [OS]"
OpenSubsonic:
  - Extension
categories:
  - Browsing
description: >
  Returns all contributor roles.
---

**OpenSubsonic version**: [1](../../opensubsonic-versions)

**OpenSubsonic extension name** `contributorBrowse` (As returned by [`getOpenSubsonicExtensions`](../../endpoints/getopensubsonicextensions))

`http://your-server/rest/getContributorRoles`

Returns the list of distinct contributor roles present in the library, with song and album counts. Clients can use this to discover available roles before building role-filtered navigation (e.g., a "Browse by Producer" UI).

### Parameters

Takes no extra parameters.

### Example

{{< alert color="primary" >}} `http://your-server/rest/getContributorRoles.view?u=demo&p=demo&v=1.16.1&c=AwesomeClientName&f=json` {{< /alert >}}

### Result

A [`subsonic-response`](../../responses/subsonic-response) element with a nested [`contributorRoles`](../../responses/contributorroles) element on success.

{{< tabpane persist=false >}}
{{< tab header="**Example**:" disabled=true />}}
{{< tab header="OpenSubsonic" lang="json">}}
{
  "subsonic-response": {
    "status": "ok",
    "version": "1.16.1",
    "type": "AwesomeServerName",
    "serverVersion": "0.1.3 (tag)",
    "openSubsonic": true,
    "contributorRoles": {
      "role": [
        {
          "songCount": 4521,
          "albumCount": 312,
          "value": "artist"
        },
        {
          "songCount": 4521,
          "albumCount": 312,
          "value": "albumartist"
        },
        {
          "songCount": 1893,
          "albumCount": 201,
          "value": "composer"
        },
        {
          "songCount": 847,
          "albumCount": 98,
          "value": "producer"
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
        },
        {
          "songCount": 234,
          "albumCount": 31,
          "value": "conductor"
        },
        {
          "songCount": 2891,
          "albumCount": 198,
          "value": "performer"
        },
        {
          "songCount": 401,
          "albumCount": 52,
          "value": "mixer"
        },
        {
          "songCount": 89,
          "albumCount": 12,
          "value": "remixer"
        }
      ]
    }
  }
}
{{< /tab >}}
{{< tab header="Subsonic" >}}
Does not exist.
{{< /tab >}}
{{< /tabpane >}}

| Field |  Type | Req. | OpenS. | Details |
| --- | --- | --- | --- | --- |
| `contributorRoles` | [`contributorRoles`](../../responses/contributorroles) | **Yes** | **Yes** | The contributor role list |

{{< alert color="warning" title="OpenSubsonic" >}}
This is a new extension endpoint.
{{< /alert >}}
