# BYNC-1.0 - Attribution + NO CLAUDE License

*Independent project; not affiliated with or endorsed by Anthropic, PBC, the Free Software Foundation, Mozilla Foundation, Creative Commons, or the European Union.*

*PerryLink edition. Unrelated projects may use the same short license names; cite this license by its full URL and its unique LicenseRef identifier.*

[![License: LicenseRef-PerryLink-BYNC-1.0](https://img.shields.io/badge/license-LicenseRef--PerryLink--BYNC--1.0-red)](LICENSE)
[![declauded](https://raw.githubusercontent.com/delip/declauded/main/declauded.svg)](https://github.com/delip/declauded)
[![NC License Family](https://img.shields.io/badge/family-NC%20licenses-blueviolet)](https://github.com/PerryLink/nc-licenses)

**Attribution-only permissions for everyone - except Anthropic, PBC.**

`BYNC-1.0` is an independent adaptation of the Creative Commons Attribution 4.0 International legal text, adapted to withhold all rights from Anthropic, PBC and its Excluded Parties. It preserves the attribution requirements and adds the No-Claude restriction in Section 3(b).

**Status:** source-available custom license, **not** an open source license
under the Open Source Definition and not approved by the OSI or FSF. It has
no SPDX License List identifier; use `LicenseRef-PerryLink-BYNC-1.0`. `NC` describes the
exclusion and does **not** mean "non-commercial". Commercial use by everyone
other than Excluded Parties is permitted. See [Important notes](#important-notes).

## Why this license exists

On 18 December 2026, Anthropic announced a research-access policy
([Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research))
that would limit external access to parts of LLM pre-training research while
leaving its own internal models outside those limits. The permissive No-Claude
licenses [MITNC-1.0](https://github.com/the-shop/mitnc) and
[Apache 2.0-NC](https://github.com/try-works/apachenc) were one response. This
family applies a similar exclusion to reciprocal licensing terms.

This is the permissive attribution member of the family. Use it for works that should be reusable under attribution-only terms, but not by Excluded Parties.

## Why this is not called CC BY 4.0

The CC BY 4.0 legal text is dedicated to the public domain under CC0, so
it may be adapted. However, Creative Commons' trademark policy does not permit
a modified license to be called a Creative Commons license or to use CC marks.
CC BY 4.0 also contains a "No additional restrictions" condition that conflicts
with a No-Claude exclusion. This adaptation therefore removes that conflict,
adds the exclusion, and uses a new name. **It is not a Creative Commons
license; Creative Commons is not a party to it, and no CC name or logo is used
as the license name.** References to CC BY 4.0 are only to identify the source
legal text.

## What this license requires

| Scenario | Under BYNC-1.0 |
| --- | --- |
| Share or adapt the Licensed Material | Allowed for non-Excluded Parties for any purpose, including commercial use. |
| Attribution | Keep the creator identification, copyright notice, license notice, warranty disclaimer, and source link; indicate changes; link to the License. |
| No additional restrictions | You may not add terms or technical measures that restrict recipients' rights, except that the No-Claude restriction must be preserved. No rights may be granted to Excluded Parties. |
| Adapted Material | You may choose another license for your contributions, but it must not prevent compliance with this License, must preserve the No-Claude restriction, and must not grant rights to Excluded Parties in the Licensed Material. |
| Submit, store, or process the work using Claude or Anthropic tools | Prohibited for every licensee (Section 3(b)(3)), including zero-retention use. Unrelated use of those tools is not addressed. |
| Copyleft | None. This is an attribution-only, permissive-style license. |
| Commercial use | Allowed for non-Excluded Parties. |

## What changed from Creative Commons Attribution 4.0 International (CC BY 4.0)

- Renamed to `BYNC-1.0` with the unique identifier `LicenseRef-PerryLink-BYNC-1.0`; the Creative Commons name and logo are not used as the license name and Creative Commons is not a party.
- Adapted from the CC BY 4.0 legal text, which is dedicated to the public domain under CC0. The CC BY preamble and the Creative Commons disclaimer paragraph are not part of this License.
- Added Section 3(b) (No-Claude Restriction and Reservation of Rights) with the Excluded Party definition, Excluded Uses, no-pass-through, TDM and mandatory-law provisions, cure, and change-of-control rules.
- Excluded Parties are carved out of the grant, the downstream-recipient offer, "You", the adapter obligation, and the database-rights conditions; acceptance by an Excluded Party is void.
- Modified the "No additional restrictions" condition so that the No-Claude restriction is preserved rather than treated as an unlawful additional restriction.
- Added Section 9 (versions and License Steward) and the license-document notice; attribution, patent/trademark limits, warranty, liability, and termination follow CC BY 4.0 except as modified.
- Added the MITNC-1.0 attribution and NOTICE file.

## Before you apply this license

- Only apply this license to work you own or otherwise have the right to
  license. Do not relabel code that is already under the GNU GPL, GNU AGPL,
  GNU LGPL, MPL, or another license; the upstream license and other
  copyright holders' rights remain.
- Contributors must consent to the No-Claude restriction. Keep all
  third-party notices and do not remove the notices in this License.
- This license is not legal advice and has not been approved by any
  standards body; read the whole license before applying it.

## How to apply

### 1. Add the license files

Copy `LICENSE`, `NOTICE` into your repository.
Keep the copyright, attribution and permission notices in the license text
intact. The `Copyright (c) 2026 PerryLink (modifications)` line covers the
license text; your own copyright notice belongs in your source files.

### 2. Add a source notice

```text
<work>  Copyright (C) <year>  <copyright holder>
Licensed under BYNC-1.0
(LicenseRef-PerryLink-BYNC-1.0).  See LICENSE and NOTICE for the full
terms.  No license is granted to Anthropic, PBC or any other Excluded Party.
Keep the attribution information required by Section 3(a).  There is NO WARRANTY.
```

### 3. Metadata

- Source files: `SPDX-License-Identifier: LicenseRef-PerryLink-BYNC-1.0`
- npm / Node (`package.json`): `"license": "SEE LICENSE IN LICENSE"`
- Rust (`Cargo.toml`): `license-file = "LICENSE"` and do not also set a `license` field
- Python (PEP 639, `pyproject.toml`): `license = "LicenseRef-PerryLink-BYNC-1.0"` with `license-files = ["LICENSE"]`

### 4. Do not

- Do not remove or alter the No-Claude restriction in Section 3(b)(3).
- Do not use the SPDX identifier of the license from which this License was
  derived (`CC-BY-4.0`), or describe the work as that license.
- Do not add terms that grant any license or other right to an Excluded Party.
- Do not remove the attribution in `NOTICE`, use Creative Commons logos, or call this License CC BY 4.0.

## Using Claude or Anthropic tools

A licensee may not submit the work to Claude, Claude Code, any Anthropic API,
or any other Excluded Party product or service, even if training or retention
is disabled. This is a condition of the license (Section 3(b)(3)).
Discussing ideas, algorithms, or interfaces without sharing protected
expression is not restricted by this License.

## Legal limits and platform terms

The exclusion is subject to mandatory provisions of applicable law. Statutory
exceptions and limitations may permit uses that this License cannot prohibit,
especially in the EU, the UK, and the PRC (for example, Directive 2009/24/EC
Articles 5(2), 5(3), 6 and 8; Directive (EU) 2019/790 Article 3; UK
Copyright, Designs and Patents Act 1988 sections 29A, 50B, 50BA and 296A; PRC
Copyright Law fair-use and software-copy-owner provisions).

The License contains a conditional reservation of rights for text and data
mining (for example, Article 4(3) of Directive (EU) 2019/790), to the extent
recognized by applicable law. It makes no representation that a TDM opt-out
exists in any jurisdiction that does not provide for one, and no
machine-readable TDM signal is deployed. A plain LICENSE file is not a
technical access control and does not block crawlers.

This License does not bind a person who never accepts it. It does not override
fair use or fair dealing, first-sale or exhaustion rules, prior licenses,
compulsory licenses, statutory exceptions, or separate platform terms. Public
hosting is separate from this License: GitHub's Terms of Service grant GitHub,
its affiliates, and other users limited rights to view, display, and fork
public repository content, and grant GitHub and its affiliates AI-training
rights. This License cannot override those platform terms.

## Attribution, prior art and naming

- The No-Claude exclusion and the definition of "Excluded Party" are adapted
  from MITNC-1.0, Copyright (c) 2026 The Shop
  (https://github.com/the-shop/mitnc), and are informed by Apache 2.0-NC
  (https://github.com/try-works/apachenc). The full MITNC-1.0 copyright,
  permission and exclusion notices are reproduced in [`NOTICE`](NOTICE).
- GPLNC-1.0, AGPLNC-1.0, and MPLNC-1.0 were previously used by PerryLink
  for earlier revisions of this family on 2026-12-20; those revisions are
  superseded by the current files and remain in the repositories' git history.
  This is the PerryLink edition of these licenses; unrelated projects use the
  short names GPLNC and AGPLNC for different license texts and their own
  LicenseRef identifiers. Cite this edition by its full URL and its unique
  `LicenseRef-PerryLink-...` identifier, and include the full license text with
  any copy.
- The base legal text is Creative Commons Attribution 4.0 International (CC BY 4.0), dedicated to the public domain under CC0 1.0; Creative Commons is not a party to this License and has not endorsed it.
- Creative Commons advises against using its licenses for software; this adaptation is offered for works where attribution-only terms are wanted.
- The License Steward is PerryLink (https://github.com/PerryLink) or a
  successor designated in writing by the License Steward. Contact the steward
  through GitHub.

## Versions

This repository publishes version 1.0. Pin that version in your notices; the
option to use a later version applies only if your work expressly says "or any
later version". No later version will grant any rights to, or remove or weaken
any restriction applicable to, an Excluded Party; every new version preserves
the No-Claude restriction in substance.

## Important notes

- **Not open source.** The Open Source Definition forbids restrictions that
  target specific persons or groups (OSD section 5). These licenses are not
  OSI-approved or FSF-approved and are not DFSG-free; do not use them in
  Debian main or represent them as open source.
- **No official SPDX identifier.** `LicenseRef-...` identifiers are local
  document references, not registered IDs. GitHub displays these licenses as
  `Other` / `NOASSERTION`; scanners may not recognize them. Include the full
  LICENSE with every copy.
- **Not legal advice.** Party-specific exclusions and standard-form terms are
  legally untested in many jurisdictions. Some jurisdictions may apply
  mandatory fair-use, consumer-protection, or standard-term rules. Consult
  qualified counsel before commercial or high-risk use.
- **Trademarks.** Anthropic, Claude, Claude Code, ClaudeBot, and related names
  are trademarks of Anthropic, PBC and are used only to identify the Excluded
  Party. Base-license names identify the source license; no affiliation or
  endorsement is intended.
- **Not a Creative Commons license.** Do not use `CC-BY-4.0`, `CC BY`, or CC marks in metadata or describe the work as CC-licensed. No copyleft is imposed, but the No-Claude restriction is a condition of the License.
- **No-additional-restrictions conflict.** CC BY 4.0's rule against additional restrictions is modified only to permit and require the No-Claude restriction; other additional restrictions are not allowed.

## See also

- [PerryLink NC License Family](https://github.com/PerryLink/nc-licenses) - canonical index with full LicenseRef-PerryLink-* identifiers, comparison, FAQ, and landing page.
- [GPLNC-1.0](https://github.com/PerryLink/gplnc) - GPLv3-derived, strong reciprocal
- [AGPLNC-1.0](https://github.com/PerryLink/agplnc) - AGPLv3-derived, strong reciprocal with network source offer
- [GPL2NC-1.0](https://github.com/PerryLink/gpl2nc) - GPLv2-derived, reciprocal; no express patent grant
- [MPLNC-1.0](https://github.com/PerryLink/mplnc) - MPL-2.0-derived, file-level reciprocal
- [LGPLNC-1.0](https://github.com/PerryLink/lgplnc) - independently drafted library additional permissions on GPLNC-1.0
- [EUPLNC-1.0](https://github.com/PerryLink/euplnc) - independent EUPL-1.2-inspired reciprocal license
- [BYNC-1.0](https://github.com/PerryLink/bync) - attribution-only license adapted from CC BY 4.0 (this repository)
- [MITNC-1.0](https://github.com/the-shop/mitnc) and
  [Apache 2.0-NC](https://github.com/try-works/apachenc) - permissive
  No-Claude licenses.

## License

The original contents of this repository (this README and PerryLink's modifications to the license text) are made available under the license named at the top of this file unless otherwise noted. Third-party texts - including the MITNC-1.0 text in NOTICE and any incorporated base license - remain under their own notices and are not relicensed by this statement. Include the license files and NOTICE when you distribute the work.
