---
title: "Contributor Browse"
linkTitle: "Contributor Browse"
OpenSubsonic:
  - Extension
description: >
  Add role-aware querying and browsing for contributor metadata.
---

**OpenSubsonic version**: [1](../../opensubsonic-versions)

**OpenSubsonic extension name** `contributorBrowse` (As returned by [`getOpenSubsonicExtensions`](../../endpoints/getopensubsonicextensions))

The [`Contributor`](../../responses/contributor) response type already exposes per-song and per-album credit data (role, subRole, artist). This extension adds the query surface that makes that data navigable — enabling clients to answer questions like "show me everything this producer worked on in my library."

## Version 1

Adds one new endpoint and parameter additions to two existing endpoints:

- [`getContributorRoles`](../../endpoints/getcontributorroles): Discover which contributor roles exist in the library, with counts.
- [`getArtist`](../../endpoints/getartist): New optional `role` parameter to filter albums/songs to those where the artist holds a specific contributor role.
- [`search3`](../../endpoints/search3): New optional `contributorRole` and `contributorName` parameters for contributor-aware search.

### Backwards compatibility

All new parameters are optional. When omitted, endpoint behaviour is identical to the existing spec. Clients unaware of this extension see no change.

### Security considerations

- `getContributorRoles` exposes aggregate library metadata (role names and counts). This is comparable to [`getGenres`](../../endpoints/getgenres) which exposes genre names and counts. No personally identifiable information is exposed.
- The `role` parameter on `getArtist` filters an existing result set — no new data access is created. No authorisation change is needed.
- The `contributorRole` and `contributorName` parameters on `search3` use the same data access as existing search. Servers must sanitise these parameters against injection (SQL, LDAP, etc.) as they would any search input.
- Substring matching on `contributorName` should use the same search infrastructure as `query` to avoid performance asymmetry.
