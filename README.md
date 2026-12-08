# AI Commons Brain

A public, read-only demonstration of a coalition brain for AI Commons: the
shared knowledge that organizations building public-interest digital solutions
can draw on, so that no one starts from zero.

It holds:

- **Open building blocks**: open-source software, data, content and AI
  systems, each with its licence and, where it applies, its Digital Public
  Good status and expiry ([`building_blocks.md`](building_blocks.md)).
- **Digital public infrastructure by country**: national identity, payments,
  data exchange and other DPI systems, at the status their sources support
  ([`dpi.md`](dpi.md), [`countries.md`](countries.md)).
- **Frameworks**: four lightweight design frameworks that carry a solution
  from discovery to product-first reuse ([`frameworks.md`](frameworks.md)).
- **Skills**: agent skills that walk a team through those frameworks in order,
  using this brain as context ([`skills/`](skills/README.md)).

Read it on the web surface in [`site/`](site/), from any AI assistant pointed
at this repository, or as plain Markdown. Every entry says where its facts came
from and when they were read; [`CONVENTIONS.md`](CONVENTIONS.md) has the rules
and [`SOURCES.md`](SOURCES.md) the sources.

## Credit

The Commons Brain is built and maintained by **Tekdi Technologies**:

- **The brain's software**: the validators, builders and web surface under
  `scripts/` and `site/` come from Tekdi Technologies' company-brain-capture
  skill, released under the MIT licence. `.skill-vendor.json` records the
  version.
- **The frameworks and skills**: the four frameworks in `frameworks/` and the
  four skills in `skills/` are by Tekdi Technologies, under CC BY 4.0. The
  Product-First, Sustainable Open Source framework is Tekdi's own; the other
  three are Tekdi's lightweight versions of generic practice.
- **The brain's design and curation**: its schema, vocabularies and source
  configuration, and the curation of what is seeded into it.

## Licensing

- **Content written for this brain**, including the frameworks and skills, is
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribute it to
  Tekdi Technologies.
- **Content seeded from third-party sources keeps its source's terms.** Each
  entry carries its own `licence` and `attribution`; nothing is relicensed
  because CC BY is this brain's default.
- **A building block's own licence** is in its `open_licences` field, copied
  exactly as its source declares it. That is the licence of the software or
  data, not of the entry describing it.

## Contributions

Closed for the demo. When they open, proposals land on a staging branch and
one steward reviews and promotes them. See [`CONVENTIONS.md`](CONVENTIONS.md).
