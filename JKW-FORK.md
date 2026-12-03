# JustKindaWorks fork of Documenso

This is the Documenso build JustKindaWorks LLC runs for e-signatures (esign.justkindaworks.com).
Documenso is free software under the GNU AGPL-3.0 (see LICENSE). As the AGPL requires, here is the full
source of the modified version we run.

Based on upstream documenso/documenso commit b5d70ee. Our changes:
- `apps/remix/server/main.js`: listen on `HOST` (default 127.0.0.1) instead of every network interface.
- `apps/remix/app/routes/_recipient+/_layout.tsx`: a footer on signing pages linking to this source
  (shown when `NEXT_PUBLIC_JKW_SOURCE_URL` is set).

Configuration (`.env`), keys, certificates and data are not part of this repository.
