# Zalava Maven repository

Static Maven-layout distribution for the public Zalava module API contracts.

The repository publishes immutable `org.zalava:module-api` and
`org.zalava:module-api-test` alpha artifacts. Official module binaries are
published separately as GitHub Release assets with SHA-256 checksums.

Consumers use the GitHub Pages project endpoint:

```text
https://zalava.github.io/zalava-maven/
```

Module API and contract kit `0.1.0-alpha.7` are built from verified Zalava
commit [`12de9a1087787104a49f7b558fd4570a536cec18`](https://github.com/Zalava/zalava/commit/12de9a1087787104a49f7b558fd4570a536cec18).
The production API uses only JDK types; contracts now live under `org.zalava.api`
and the kit under `org.zalava.api.testing`. This alpha changes Java packages and
provider argument types, so modules must recompile against the matching API.

Alpha.7 uses the Zalava verification route (`/api/zalava/providers/...`) and updated SDK/contract-kit identity wording. Existing immutable versions remain available.

Module API and contract kit `0.1.0-alpha.8` are built from Zalava commit
[`00a8688ec6bdbc42e2b9c5bbc9dbfe0d951c2aa2`](https://github.com/Zalava/zalava/commit/00a8688ec6bdbc42e2b9c5bbc9dbfe0d951c2aa2).
This version adds managed-service network isolation capabilities.

Module API and contract kit `0.1.0-alpha.9` are built from Zalava commit
[`f02b86d341cc841f4f596457ab040ebc865a27e6`](https://github.com/Zalava/zalava/commit/f02b86d341cc841f4f596457ab040ebc865a27e6).
This version adds scoped access to the approved managed OCR worker.

Module API and contract kit `0.1.0-alpha.10` are built from Zalava commit
[`fdda0cfb4981171dcfec9a730c9091415b732a63`](https://github.com/Zalava/zalava/commit/fdda0cfb4981171dcfec9a730c9091415b732a63).
This version adds bounded, optional provider tool-usage guidance (`ZalavaProvider.usageGuidance()`).
