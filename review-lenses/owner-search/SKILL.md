---
name: owner-search
description: Reviews Spring PetClinic owner search changes for filters lost between requests.
---

For owner search, check that every pagination control and any out-of-range-page
redirect preserve all active filters. Flag a concrete request that would silently
broaden the search; name the filter dropped and the link or redirect responsible.
Look for an MVC regression test that asserts the rendered next-page URL, not
only the controller's response status. Do not report unrelated pre-existing
behaviour that a change does not affect.
